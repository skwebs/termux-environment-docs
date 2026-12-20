# Windows 11 integration: mount Termux with SSHFS-Win

This guide explains how to access an Android device's Termux HOME directory from Windows 11 using **WinFsp**, **SSHFS-Win** and the OpenSSH server built into Termux. It also explains how to automate the mount safely.

The examples use a Windows drive letter of `T:` and the common Termux SSH port `8022`. Change these values if they conflict with an existing drive or your SSH configuration.

## 1. How the connection works

The connection direction is **Windows 11 → Android Termux**. Windows initiates the connection; Termux is the SSH server.

```text
Windows 11
  File Explorer / PowerShell / code editor
              |
              | T:              v
  SSHFS-Win
              |
              v
  WinFsp filesystem layer
              |
              | SSH over trusted local network
              | TCP port 8022 (common Termux port)
              v
  Android device — Termux sshd
              |
              v
  Termux HOME directory
```

The mapped drive is a remote filesystem, not a local disk. The Android device, Termux SSH server and network connection must remain available while Windows uses the drive.

## 2. Requirements

- Windows 11.
- Termux installed on Android.
- OpenSSH installed in Termux.
- WinFsp installed on Windows.
- SSHFS-Win installed on Windows.
- Both devices connected to a trusted network that permits device-to-device traffic.
- The Termux username and current Android device LAN address.
- An SSH authentication method configured and tested.

Use a DHCP reservation in the router if you want the Android device's LAN address to remain stable. A reservation is preferable to assuming that a device will always receive the same address.

## 3. Install WinFsp and SSHFS-Win

Install WinFsp and SSHFS-Win using their official releases:

- [WinFsp releases](https://github.com/winfsp/winfsp/releases)
- [SSHFS-Win releases](https://github.com/winfsp/sshfs-win/releases)

Follow the installers' instructions and restart File Explorer or sign out and back in if the SSHFS network provider is not immediately available.

A common SSHFS-Win installation path is:

```text
C:\Program Files\SSHFS-Win\bin\sshfs-win.exe
```

Check whether the executable exists:

```powershell
Test-Path 'C:\Program Files\SSHFS-Win\bin\sshfs-win.exe'
```

If the result is `False`, locate the installed executable and use that path in later commands. Installation paths can differ by version or installation choice.

## 4. Prepare the Termux SSH server

On Android, open Termux and install OpenSSH if necessary:

```fish
pkg install openssh
```

Check whether the SSH server is running:

```fish
pgrep -a sshd
```

If it is not running, start it:

```fish
sshd
```

Termux commonly uses TCP port `8022`. Confirm the configured port on the Android device rather than assuming it.

Find the Termux username:

```fish
whoami
```

Find the Android device's current Wi-Fi IPv4 address in Android network settings or the router's connected-device list. Do not use a historical IP address from an old connection attempt.

### Optional: start sshd when Fish opens

If Fish is the interactive shell, this block starts the SSH server when an interactive Fish session opens, provided it is not already running:

```fish
if status is-interactive
    if not pgrep -x sshd >/dev/null 2>&1
        sshd
    end
end
```

Add it to `~/.config/fish/config.fish` only if this startup behaviour is wanted. It is not Android boot startup. Android battery management can still suspend or stop Termux.

## 5. Test network access before mounting

On Windows, open PowerShell and test the Android device's current LAN address:

```powershell
Test-NetConnection ANDROID_LAN_IP -Port 8022
```

Replace `ANDROID_LAN_IP` with the Android device's actual address. A successful test should report:

```text
TcpTestSucceeded : True
```

This confirms TCP reachability only. It does not verify SSH credentials or permissions.

Next, test SSH authentication:

```powershell
ssh -p 8022 TERMUX_USERNAME@ANDROID_LAN_IP
```

Replace both placeholders. Verify the SSH host-key fingerprint when connecting for the first time. Resolve network, host-key and authentication errors before troubleshooting SSHFS.

## 6. Mount Termux HOME as a Windows drive

SSHFS-Win supports several connection prefixes and authentication modes. The following example uses the `sshfs.k` key-based mode and the common Termux port 8022.

Open PowerShell:

```powershell
& 'C:\Program Files\SSHFS-Win\bin\sshfs-win.exe' svc '\\sshfs.k\TERMUX_USERNAME@ANDROID_LAN_IP!8022' T:
```

Replace:

- `TERMUX_USERNAME` with the username returned by `whoami` in Termux.
- `ANDROID_LAN_IP` with the Android device's current LAN address.
- `T:` with an unused Windows drive letter if T: is already assigned.

The command uses SSHFS-Win's `svc` mode and `sshfs.k` prefix. The key mode expects the relevant Windows-side SSH key configuration to be in place. Follow the SSHFS-Win documentation for its key lookup and service-account requirements; do not assume every key or passphrase arrangement works with every prefix.

If the SSHFS-Win executable is installed elsewhere, replace the executable path.

### Alternative: use File Explorer's Map Network Drive

1. Open File Explorer and select **This PC**.
2. Choose **Map network drive**.
3. Select an unused drive letter.
4. Enter the SSHFS-Win UNC path:

```text
\\sshfs\TERMUX_USERNAME@ANDROID_LAN_IP!8022
```

5. Complete the wizard and provide the required SSH credentials.

The exact wizard placement can vary by Windows 11 build. If the mapping method does not work, first test the SSHFS-Win command directly in PowerShell to isolate the issue.

### Verify the mapped drive

```powershell
Get-PSDrive T -ErrorAction SilentlyContinue
Test-Path 'T:\'
```

Open File Explorer → This PC. The remote Termux HOME should appear under the selected drive letter.

## 7. Mount only a project directory (optional)

Mounting the complete Termux HOME is convenient but exposes more files to Windows applications. If only project files are needed, mount a narrower directory instead.

For example, with a `projects` directory under Termux HOME:

```text
\\sshfs\TERMUX_USERNAME@ANDROID_LAN_IP!8022\projects
```

Use the SSHFS-Win path syntax documented for the installed version. Do not mount sensitive locations such as `~/.ssh`, credential stores or private backup directories for routine work.

## 8. Unmount safely

Close files and editors using the remote drive and wait for transfers to finish. Then disconnect the mapping:

```powershell
net use T: /delete
```

Replace T: if another drive letter was selected. Disconnecting the mapping does not delete remote files.

If the mount was created as a standalone SSHFS-Win process rather than a Windows network mapping, use the unmount procedure documented by that SSHFS-Win version. Do not terminate unrelated SSH processes.

## 9. Automate mounting at Windows logon

A PowerShell script and Windows Task Scheduler can mount the Android directory automatically. Automation should be added only after a manual mount works reliably.

A robust mount script should:

1. Check whether the selected drive letter is already mounted.
2. Confirm that the Android device is reachable on the configured SSH port.
3. Retry for a bounded period if the phone/tablet is asleep or Termux has not started.
4. Distinguish network failure from authentication or path errors.
5. Start no more than one mount process.
6. Wait until the drive is actually accessible before reporting success.
7. Log useful diagnostic information without recording passwords, private keys or tokens.
8. Return a meaningful exit code for Task Scheduler and shortcut callers.

A Scheduled Task can run at user logon, but it cannot guarantee that Android is awake or that Termux's SSH server is already running. A bounded retry loop and a clear timeout message are preferable to launching duplicate mount processes.

Example user-facing message when the Android SSH server is confirmed unavailable:

```text
Termux SSH Server is not running, open Termux and run sshd
```

Use this message only for a confirmed server-unavailable condition. A wrong key, wrong username, changed IP, occupied drive letter, missing executable or WinFsp error should have a different diagnostic.

### Suggested script separation

For maintainability, use separate responsibilities:

| Script | Responsibility |
|---|---|
| `Mount-Termux.ps1` | Check connectivity and mount the remote directory |
| `Open-Termux-Home.ps1` | Ensure the mount is ready, then open it in File Explorer |

These are example filenames; use names that fit your own environment. Store scripts in a controlled local directory, restrict write access, and do not embed passwords or private keys in them.

## 10. Troubleshooting

| Symptom | Checks |
|---|---|
| Connection timed out | Android awake, correct current IP, same trusted network, no guest/client isolation |
| Connection refused | Termux `sshd` running and listening on the expected port |
| Permission denied | Correct Termux username, host-key trust and client key configuration |
| SSH works but mount fails | SSHFS-Win prefix, key mode, executable path, WinFsp installation and drive-letter conflict |
| Drive appears but cannot open | Wait for mount readiness; inspect SSHFS process and WinFsp errors |
| First click fails, second click works | Check task timing, duplicate mount processes, retry logic and whether Explorer opens before the drive is ready |
| Drive disappears after idle | Android battery/background restrictions, Wi-Fi sleep and SSHFS connection settings |

Useful checks:

```powershell
Test-NetConnection ANDROID_LAN_IP -Port 8022
Get-PSDrive T -ErrorAction SilentlyContinue
Test-Path 'T:\'
Get-Process sshfs-win -ErrorAction SilentlyContinue
```

Run only the checks relevant to the symptom. A successful TCP test does not prove that SSH authentication or the filesystem mount will succeed.

## 11. Security and reliability

- Use a trusted private network. Do not expose Termux SSH to the public internet with router port forwarding.
- Keep private keys on the device that owns them; copy only public keys to destinations.
- Verify host-key fingerprints and investigate unexpected changes.
- Restrict access to PowerShell scripts and SSH configuration files.
- Never put passwords, tokens or private keys in scripts, logs, shared folders or public repositories.
- Avoid mounting sensitive configuration and credential directories.
- Keep backups before changing SSHFS-Win, WinFsp, drive mappings or Scheduled Tasks.
- Avoid simultaneous edits to the same file from multiple devices.
- Treat the mapped drive as remote storage; network loss can interrupt writes.

## 12. References

- [SSHFS-Win official README and UNC syntax](https://github.com/winfsp/sshfs-win)
- [WinFsp project](https://github.com/winfsp/winfsp)
- [Microsoft Learn: OpenSSH for Windows](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_overview)
