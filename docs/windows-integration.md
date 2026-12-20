# Windows integration: SSHFS-Win, WinFsp and the Termux T: drive

This chapter documents the Windows-to-Termux file-access workflow. The established setup uses Windows 11, WinFsp, SSHFS-Win, a PowerShell mount script and a Scheduled Task intended to attempt mounting at Windows logon.

The exact PowerShell script and Task Scheduler XML were not present in the uploaded Termux archive. This chapter explains the underlying workflow and safe diagnostic order; it does not pretend that an uninspected script is the current working version.

## 1. How the mount works

~~~text
Windows File Explorer
        |
        | drive letter (example: T:)
        v
SSHFS-Win network provider
        |
        v
WinFsp filesystem layer
        |
        | SSH connection over Wi-Fi
        v
Termux sshd on PHONE (typically TCP 8022)
        |
        v
Remote Termux directory
~~~

WinFsp provides the Windows filesystem interface. SSHFS-Win connects to the remote SSH server and exposes the remote directory as a Windows drive. The drive is not a local disk; file operations depend on the phone, Wi-Fi and SSH connection remaining available.

## 2. Install and verify dependencies

Install WinFsp and SSHFS-Win using the official installers or the WinGet command documented in [File sharing](file-sharing.md).

Check that Windows can run SSH:

~~~powershell
Get-Command ssh
~~~

Check the Termux SSH server on PHONE:

~~~fish
pgrep -a sshd
~~~

If the server is not running:

~~~fish
sshd
~~~

Before debugging SSHFS, establish a normal SSH connection from Windows:

~~~powershell
ssh -p 8022 TERMUX_USERNAME@PHONE_LAN_IP
~~~

If this fails, fix the network, server, port or authentication first. SSHFS adds a filesystem layer; it cannot repair a failed SSH connection.

## 3. Understand the UNC path

SSHFS-Win's home-relative UNC form is:

~~~text
\\sshfs\REMOTE_USER@HOST!PORT\REMOTE_PATH
~~~

For Termux, replace the placeholders with the phone's Termux username and LAN address and use port 8022. The !PORT portion is how SSHFS-Win selects a non-default port.

- REMOTE_USER is the username on PHONE, not the Windows username.
- HOST is PHONE's private LAN IP or resolvable host name.
- PORT is 8022 for the usual Termux setup.
- REMOTE_PATH is optional and relative to the remote user's home directory with the sshfs prefix.

SSHFS-Win also documents sshfs.r for paths relative to the remote filesystem root. Do not add a root-relative prefix unless you specifically need it.

## 4. Test a temporary drive mapping

Use an unused drive letter for the first test. Do not take over T: if the existing scheduled task or mount script already manages it.

In PowerShell:

~~~powershell
net use X: \\sshfs\TERMUX_USERNAME@PHONE_LAN_IP!8022
~~~

Windows prompts for SSH credentials if they are not already available. After the connection succeeds, open This PC in File Explorer and inspect X:.

List current mappings:

~~~powershell
net use
~~~

Disconnect the test drive:

~~~powershell
net use X: /delete
~~~

This removes the mapping; it does not delete files on PHONE. Do not disconnect while a copy or editor operation is in progress.

## 5. Mount only the project directory where possible

For routine development, mount a specific project directory rather than the entire Termux HOME. For example, a remote projects folder can be addressed relative to the Termux home directory:

~~~text
\\sshfs\TERMUX_USERNAME@PHONE_LAN_IP!8022\projects
~~~

This limits routine Windows access and reduces the chance of accidental changes to .ssh, .config, .cache or .local.

The earlier T: mount exposed Termux HOME. Do not change a working mount until the current script, scheduled task and usage requirements have been reviewed.

## 6. Understand the logon Scheduled Task

A logon task can start before PHONE is awake, connected to Wi-Fi or running sshd. A reliable mount process therefore needs to:

1. Check whether the drive is already mounted.
2. Confirm the destination is reachable on the intended SSH port.
3. Wait/retry for a bounded period if the phone is not ready.
4. Distinguish connection refusal/timeout from authentication failure.
5. Mount only after the server is reachable.
6. Log useful failure information without writing passwords or private keys to logs.
7. Avoid opening duplicate mount processes or replacing an unrelated drive.

A retry loop cannot guarantee success if Android suspends Termux or the phone remains offline. It should stop after a reasonable timeout and display a clear message.

The requested unavailable-server message is:

~~~text
Termux SSH Server is not running, open Termux and run sshd
~~~

The script should show this only when it has evidence that the SSH service is unavailable. Authentication failure, wrong remote path, occupied drive letter and WinFsp errors need distinct messages.

## 7. Diagnose the first-click / second-click delay

If the first click on a shortcut fails but the second succeeds after waiting, likely causes include:

- The scheduled task or mount script has not finished its retry loop.
- The phone is not yet awake or SSH has not started.
- The drive letter is registered before the remote mount is ready.
- A stale mount process or mapping remains from a previous attempt.
- File Explorer is opening the drive while the mount is still being established.

Do not solve this by starting multiple overlapping mount processes. Inspect the script's process checks, retry timing, exit codes and Task Scheduler history first.

## 8. Troubleshooting sequence

1. On PHONE, run pgrep -a sshd.
2. From Windows, test SSH using ssh -p 8022.
3. Confirm the username and authentication method.
4. Confirm the remote directory exists.
5. Check whether the drive letter is already mapped with net use.
6. Check WinFsp and SSHFS-Win installation.
7. Inspect the PowerShell process exit code and Task Scheduler history.
8. Test with a temporary drive letter before changing the normal T: workflow.

## 9. Security and reliability

- Keep private keys in the originating device's private storage.
- Do not put SSH passwords in PowerShell scripts.
- Do not expose ~/.ssh through an everyday mount.
- Avoid mounting the entire Termux HOME if only projects are required.
- Use a trusted Wi-Fi network and do not configure public router port forwarding.
- Keep backups before changing scripts or scheduled tasks.
- Treat remote writes as network operations; Wi-Fi loss during a write can interrupt the operation.

## What is not yet documented as verified

The exact current PowerShell mount script, scheduled task action/trigger, SSHFS-Win executable path, retry interval, logging path and Windows SSH configuration were not included in the PHONE portable archive. They must be inspected from Windows before this manual can reproduce the current automation line for line.

## References

- [SSHFS-Win README and UNC path syntax](https://github.com/winfsp/sshfs-win)
- [WinFsp project](https://github.com/winfsp/winfsp)
