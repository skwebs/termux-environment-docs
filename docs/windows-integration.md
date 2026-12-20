# Windows 11 integration: the established Termux T: drive

This chapter documents the actual Windows 11 ↔ Termux workflow established across the earlier setup sessions. It is not a generic OpenSSH Server installation guide.

## 1. The real connection architecture

The normal file-browsing direction is **Windows 11 PC → Android PHONE (Termux)**. Windows runs the SSHFS-Win client and mounts the phone's Termux HOME as drive `T:`. Termux runs the SSH server on port `8022`.

```text
Windows 11 PC
  File Explorer / PowerShell / VS Code
              |
              | T:              v
  SSHFS-Win (sshfs-win.exe, svc mode)
              |
              v
  WinFsp filesystem layer
              |
              | SSH over the local Wi-Fi network
              | TCP port 8022
              v
  Android PHONE — Termux sshd
              |
              v
  /data/data/com.termux/files/home
  (Termux HOME)
```

The T: drive is a network filesystem mount, not a local disk or Android shared-storage shortcut. Windows applications can browse the mounted Termux HOME while the phone, Termux SSH server and network connection remain available.

## 2. Confirmed Windows and Android settings

The following values are based on the user's earlier successful tests and later configuration snapshots. They are not universal defaults.

| Setting | Observed setup |
|---|---|
| Windows | Windows 11 |
| PowerShell | PowerShell 7.7.1 observed in December 2026; earlier setup used 7.6.6 |
| SSHFS-Win executable | `C:\Program Files\SSHFS-Win\bin\sshfs-win.exe` |
| Filesystem provider | WinFsp |
| Drive letter | `T:` |
| Remote directory | Termux HOME |
| Termux SSH port | `8022` |
| Termux username | Device-generated username; keep private in public docs |
| SSHFS-Win mode/prefix | `svc` with `\\sshfs.k\` |
| Automation | PowerShell scripts plus a Windows Scheduled Task at logon |
| Fish behavior | Starts `sshd` when an interactive Fish session opens, if it is not already running |

### LAN address history — do not hardcode an old address

The phone's Wi-Fi address was observed as `192.168.1.7` during the initial October setup, then `192.168.1.5` during a later successful port test. This proves the address changed. Treat both as historical examples only; obtain the phone's current Wi-Fi address before connecting.

The confirmed later test was:

```powershell
Test-NetConnection 192.168.1.5 -Port 8022
```

The result was `TcpTestSucceeded : True`. Earlier, the same test succeeded against `192.168.1.7:8022`.

Do not publish a current private IP, Termux username, Wi-Fi name, MAC address, private key or password in a public manual. The public examples below use placeholders.

## 3. Installations used on Windows

The setup uses:

- **WinFsp** — provides the Windows filesystem interface used by SSHFS-Win.
- **SSHFS-Win** — provides the SSH filesystem mount and Windows network provider.

The observed SSHFS-Win executable path is:

```text
C:\Program Files\SSHFS-Win\bin\sshfs-win.exe
```

Check that the executable exists in PowerShell:

```powershell
Test-Path 'C:\Program Files\SSHFS-Win\bin\sshfs-win.exe'
```

A result of `True` confirms that file exists at that path. If it returns `False`, inspect the installed SSHFS-Win location rather than assuming the path.

Do not reinstall working components just because a newer version exists. First inspect the installed versions and confirm the mount works.

## 4. Termux-side SSH server

On PHONE, Termux OpenSSH listens on port `8022` in the established setup.

Check the process:

```fish
pgrep -a sshd
```

Start it manually if it is not running:

```fish
sshd
```

The active PHONE Fish configuration also contains this interactive-startup block:

```fish
# SSH SERVER AUTO-START
if status is-interactive
    if not pgrep -x sshd >/dev/null 2>&1
        sshd
    end
end
```

This means opening an interactive Fish session starts `sshd` if no process with the exact name is found. It is **not Android boot startup** and does not guarantee Android will keep Termux alive indefinitely. Android battery/background restrictions can suspend or stop the process.

To verify the TCP port from Windows, use the current phone address:

```powershell
Test-NetConnection PHONE_LAN_IP -Port 8022
```

A successful result should show `TcpTestSucceeded : True`. This tests TCP reachability, not SSH authentication.

## 5. The working SSHFS-Win command

The successful command pattern recorded during setup was:

```powershell
& 'C:\Program Files\SSHFS-Win\bin\sshfs-win.exe' svc '\\sshfs.k\TERMUX_USERNAME@PHONE_LAN_IP!8022' T:
```

Replace:

- `TERMUX_USERNAME` with the output of `whoami` in the PHONE's Termux.
- `PHONE_LAN_IP` with the phone's current Wi-Fi IPv4 address.
- Keep `!8022` because the Termux SSH service uses port 8022.
- Keep `T:` because this is the established drive letter.

The actual historical command used the SSHFS-Win `svc` mode and the `sshfs.k` prefix. Do not casually replace it with a different UNC prefix: SSHFS-Win prefixes select different authentication and path behaviours. The command was successfully tested with the observed Termux account and phone address at that time.

The `sshfs.k` key mode uses SSHFS-Win's documented key-based connection behaviour. Ensure the Windows-side key expected by that mode is correctly installed and readable by the Windows account running the mount. Do not put a private key in the repository or copy it into public documentation.

## 6. Validate the connection in layers

Run these checks in order. This avoids trying to debug a drive mount when the phone's SSH service is not reachable.

### Check 1 — PHONE SSH server

In Termux:

```fish
pgrep -a sshd
```

If no server process is present, open Termux and run `sshd`. The configured interactive Fish startup should normally start it when Fish opens.

### Check 2 — Windows network reachability

In PowerShell, replace the placeholder with the phone's current Wi-Fi address:

```powershell
Test-NetConnection PHONE_LAN_IP -Port 8022
```

Expected: `TcpTestSucceeded : True`.

If false, check that the phone is awake, both devices are on the same trusted Wi-Fi, the IP is current, and the SSH server is running. Guest Wi-Fi or access-point/client isolation can block device-to-device traffic.

### Check 3 — SSH authentication

Test a normal SSH connection before running SSHFS:

```powershell
ssh -p 8022 TERMUX_USERNAME@PHONE_LAN_IP
```

Use the same Termux username and current phone address. Resolve host-key or authentication errors before troubleshooting the mount.

### Check 4 — SSHFS-Win mount

Run the SSHFS-Win command from section 5. Then inspect:

```powershell
Get-PSDrive T -ErrorAction SilentlyContinue
Test-Path 'T:\'
```

Open File Explorer and select This PC. The mounted Termux HOME should appear as `T:`.

### Check 5 — Disconnect only when safe

After closing files and editors using the remote drive and waiting for transfers to finish:

```powershell
net use T: /delete
```

This removes the Windows mapping. It does not delete files in Termux. If the mount was created by a running SSHFS-Win process rather than the Windows network mapping layer, inspect that process and use its documented unmount method instead of killing unrelated SSH processes.

## 7. Existing PowerShell automation

The established Windows workflow uses two PowerShell scripts:

| Script | Role |
|---|---|
| `Mount-Termux.ps1` | Mounts Termux HOME as `T:` |
| `Open-Termux-Home.ps1` | Opens the mounted Termux HOME in File Explorer |

A Windows Scheduled Task is configured to attempt the mount at Windows logon. A desktop shortcut is used to open Termux HOME through the PowerShell workflow.

The automation is expected to check whether a mount already exists, wait for the phone/SSH endpoint to become reachable, and then mount. The exact current script files and Task Scheduler XML were not included in the Termux portable archive, so this manual does not invent their full contents or claim that a newly written script is identical to the user's working copy.

Before editing either script, make a copy of the current Windows files. Keep the two scripts' connection settings consistent:

- Drive: `T:`
- SSH port: `8022`
- SSHFS-Win executable: `C:\Program Files\SSHFS-Win\bin\sshfs-win.exe`
- SSHFS-Win mode: `svc`
- SSHFS prefix: `\\sshfs.k\`
- Remote path: Termux HOME
- Username and phone IP: obtain current values; do not assume historical values are still valid.

## 8. First-click / second-click issue

A previously reported behaviour was that the first click on the desktop shortcut did not open the drive, but a second click after waiting did. The likely area to inspect is the ordering and readiness checks between the shortcut, PowerShell script, SSHFS-Win mount and File Explorer.

The intended workflow should:

1. Check whether `T:` is already mounted.
2. Test reachability of the phone on TCP port 8022.
3. Wait/retry for a bounded period if the phone is not ready.
4. Start one mount process only; avoid overlapping mounts.
5. Wait until `T:\` is actually accessible.
6. Open File Explorer only after the mount is ready.
7. Show a clear message if the SSH server is unavailable.

The requested unavailable-server message is:

```text
Termux SSH Server is not running, open Termux and run sshd
```

Do not show this message for every failure. A wrong username/key, changed IP, occupied drive letter, missing executable or WinFsp error is a different fault and needs its own diagnostic.

## 9. Network and security boundaries

- Use the trusted local Wi-Fi network for this LAN-only workflow.
- Do not configure router port forwarding for Termux port 8022.
- The phone's IP is not permanently fixed; the recorded address changed from `192.168.1.7` to `192.168.1.5`. Use the current address or a router DHCP reservation after verifying the router configuration.
- Keep the Android-generated Termux username unchanged. It is supplied by the Termux installation and can change if Termux is uninstalled/reinstalled.
- Keep private SSH keys on the device that owns them. Only public keys may be copied to a destination.
- Do not mount `~/.ssh`, `.env` files, tokens, private backups or credential stores for routine work.
- The established T: drive exposes the whole Termux HOME. This is the user's existing workflow; do not silently narrow it to `~/projects` without reviewing the scripts and the user's actual needs.
- Avoid editing the same project simultaneously from multiple devices through the network mount.
- Back up the current scripts and important Termux data before changing SSHFS-Win, WinFsp, drive mappings or Task Scheduler.

## 10. Android → Windows is a separate, currently unverified direction

The verified setup described above is Windows acting as SSH client/SSHFS mount client and Termux PHONE acting as SSH server. This does **not** prove that Windows OpenSSH Server is installed or enabled.

For Termux to initiate an SSH/SFTP connection into Windows, Windows must separately run an SSH server and allow inbound connections on a trusted network. Do not install or enable that server merely to reproduce the existing T: mount; it is not required for Windows-to-Termux access. Treat Android-to-Windows SFTP as a separate optional configuration and verify the Windows server before documenting it as part of the active setup.

## 11. What must be inspected on Windows to reproduce automation exactly

To document the user's automation line-for-line, inspect the existing files on the Windows PC:

- The complete contents of `Mount-Termux.ps1`.
- The complete contents of `Open-Termux-Home.ps1`.
- The Scheduled Task name, trigger, action, arguments, working directory, run-as identity and settings.
- The desktop shortcut target and arguments.
- The current SSH config and key filename, without sharing private key contents.

Redact usernames, IPs, local profile paths if desired, key material and any credentials before sharing. Never upload private keys or passwords.

## References

- [SSHFS-Win official README and UNC syntax](https://github.com/winfsp/sshfs-win)
- [WinFsp project](https://github.com/winfsp/winfsp)
- [Microsoft Learn: OpenSSH for Windows](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_overview)
