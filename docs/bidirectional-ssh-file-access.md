# Bidirectional SSH file access: Windows PC ↔ Android Termux

This guide explains how to transfer files in both directions between a Windows 11 computer and an Android device running Termux. It covers the PHONE and TABLET roles separately: each Android device runs its own SSH server and has its own username, address and host key.

The key idea is that **the device receiving a connection must run the SSH server**. The device sending or browsing files runs an SSH client such as `ssh`, `sftp` or `scp`.

## 1. Understand the two directions

| What you want to do | SSH server runs on | Client runs on | Typical port |
|---|---|---|---:|
| Windows PC → Android Termux | Android Termux | Windows | 8022 |
| Android Termux → Windows PC | Windows OpenSSH Server | Termux | 22 |
| Windows File Explorer → Termux files | Android Termux | SSHFS-Win on Windows | 8022 |
| Termux → another Termux device | Destination Android Termux | Source Termux | 8022 |

A connection is not automatically bidirectional just because SSH works in one direction. To initiate connections both ways, configure an SSH server on both Windows and Android.

> **Important:** The port numbers above are defaults used in this guide. Confirm the actual listening port on your own devices. Termux commonly uses 8022 because Android apps cannot normally bind to privileged ports; Windows OpenSSH normally uses 22.

## 2. Prepare the network and identify each device

For the initial setup, connect the PC and Android device to the same trusted Wi-Fi network. Guest Wi-Fi and router client/AP isolation can prevent devices from reaching each other.

On each Android device, open Termux and run:

~~~fish
whoami
ip route
~~~

- `whoami` prints the Termux account name required by the remote client.
- `ip route` helps identify the active network interface and gateway. It does not always print the phone's LAN address in an obvious way.

To inspect interface addresses, try:

~~~fish
ip -4 addr
~~~

Find the address assigned to the Wi-Fi interface. Do not use the mobile-data carrier address for a local Wi-Fi connection. Android may change its Wi-Fi address, so a DHCP reservation in the router is preferable to hard-coding a temporary address.

On Windows, open PowerShell:

~~~powershell
ipconfig
~~~

Find the IPv4 address under the connected Wi-Fi adapter. Keep the PC and Android addresses as separate values. In the examples below, replace all placeholders:

- `PHONE_USER`: username printed by `whoami` on the phone.
- `PHONE_IP`: phone's current/reserved Wi-Fi IPv4 address.
- `WINDOWS_USER`: Windows account name used for SSH login.
- `WINDOWS_IP`: PC's current/reserved Wi-Fi IPv4 address.

Do not copy these placeholder names literally.

## 3. Configure Android as an SSH server

Do this on the Android device that Windows must access. Repeat separately on PHONE and TABLET if both should be reachable.

### 3.1 Install OpenSSH

In Termux:

~~~fish
pkg update
pkg install openssh
~~~

This installs the SSH client and server tools. The PHONE environment in this documentation already has OpenSSH installed; the command is included for a fresh Termux installation. Review package prompts before confirming.

### 3.2 Start the SSH server

~~~fish
sshd
~~~

Termux OpenSSH normally listens on TCP port 8022. Starting `sshd` does not open the server to the public internet; it listens on the device's network interfaces according to its configuration.

Check the process:

~~~fish
pgrep -a sshd
~~~

If Netcat is installed, test the local port:

~~~fish
nc -zv 127.0.0.1 8022
~~~

A successful TCP test confirms that something is listening locally. It does not prove that remote authentication or Wi-Fi routing works.

### 3.3 Optional: start sshd when opening an interactive Fish shell

If the desired behaviour is to start SSH when you open Termux/Fish, add this block to the existing Fish configuration:

~~~fish
if status is-interactive
    if not pgrep -x sshd >/dev/null 2>&1
        sshd
    end
end
~~~

Place it in `~/.config/fish/config.fish`. Do not replace the rest of the file: merge this block into the existing configuration. It runs when an interactive Fish shell starts; it is **not** an Android boot service. Android battery management may still suspend Termux or its processes.

To start it manually at any time:

~~~fish
sshd
~~~

### 3.4 Confirm the Android SSH account

~~~fish
whoami
echo $HOME
~~~

The remote login uses the Termux username, not the Android device name, Google account or Windows username.

## 4. Direction A — access Android files from Windows

In this direction, Android is the SSH server and Windows is the client. You do **not** need to install or enable Windows OpenSSH Server for this direction.

### 4.1 Check the Windows SSH client

Open PowerShell:

~~~powershell
ssh -V
sftp
~~~

If Windows reports that `ssh` or `sftp` is not recognised, install the Windows OpenSSH Client from **Settings → System → Optional features → View features**, select **OpenSSH Client**, and install it. Reopen PowerShell afterwards.

### 4.2 Connect to Termux with SSH

~~~powershell
ssh -p 8022 PHONE_USER@PHONE_IP
~~~

Explanation:

- `ssh` starts the secure remote shell client.
- `-p 8022` selects the Termux SSH port. SSH uses lowercase `-p`.
- `PHONE_USER` is the username printed by `whoami` on Android.
- `PHONE_IP` is the Android device's Wi-Fi address.

On first connection, SSH displays the server host-key fingerprint and asks whether to trust it. Verify the fingerprint through a trusted channel before accepting. After authentication, the remote shell prompt should be from Termux. Type `exit` to disconnect.

### 4.3 Browse and transfer files with SFTP

Start an SFTP session:

~~~powershell
sftp -P 8022 PHONE_USER@PHONE_IP
~~~

SFTP uses uppercase `-P` for the port (unlike SSH's lowercase `-p`).

At the `sftp>` prompt:

| Command | Purpose |
|---|---|
| `pwd` | Show current remote directory on Android |
| `ls -la` | List remote Android files |
| `lpwd` | Show current local Windows directory |
| `lls` | List local Windows files |
| `cd projects` | Change remote directory |
| `lcd C:/Users/WINDOWS_USER/Downloads` | Change local Windows directory |
| `get notes.md` | Download Android file to the local directory |
| `put sample.zip` | Upload local file to the current Android directory |
| `get -r folder` | Download a directory recursively |
| `put -r folder` | Upload a directory recursively |
| `exit` | Close SFTP |

Example: download a file from Android to the Windows Downloads folder:

~~~sftp
lcd C:/Users/WINDOWS_USER/Downloads
cd projects
ls -la
get notes.md
exit
~~~

Example: upload a Windows file to the Android Termux home directory:

~~~sftp
lpwd
put sample.zip
exit
~~~

Use `lcd` to select the local Windows folder and `cd` to select the remote Android folder. Quote paths that contain spaces. Confirm the target with `pwd` or `lpwd` before transferring.

### 4.4 Copy a file directly with SCP

Upload from Windows to Android:

~~~powershell
scp -P 8022 .\sample.zip PHONE_USER@PHONE_IP:~
~~~

Download from Android to the current Windows folder:

~~~powershell
scp -P 8022 PHONE_USER@PHONE_IP:~/notes.md .
~~~

SCP uses uppercase `-P` for the port. The `~` destination means the remote Termux home directory. Use SFTP when you need to browse and select multiple files interactively.

## 5. Direction B — access Windows files from Android

In this direction, Windows is the SSH server and Termux is the client. Configure this only if you want the Android device to initiate connections to the PC.

### 5.1 Install Windows OpenSSH Server

On Windows 11:

1. Open **Settings → System → Optional features**.
2. Select **View features** next to Add an optional feature.
3. Search for **OpenSSH Server**.
4. Select it and complete installation.
5. Open PowerShell as Administrator.

Alternatively, inspect the feature from an elevated PowerShell:

~~~powershell
Get-WindowsCapability -Online | Where-Object Name -like 'OpenSSH.Server*'
~~~

If it is not installed, install it:

~~~powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
~~~

This adds the Windows SSH server capability. It is separate from the OpenSSH Client.

### 5.2 Start the SSH service

In Administrator PowerShell:

~~~powershell
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
Get-Service sshd
~~~

- `Start-Service` starts the SSH server now.
- `Set-Service` configures it to start automatically with Windows.
- `Get-Service` verifies the service state.

The expected service status is `Running`.

### 5.3 Check the Windows firewall rule

Windows OpenSSH Server installation normally creates an inbound firewall rule named `OpenSSH-Server-In-TCP`. Inspect it:

~~~powershell
Get-NetFirewallRule -Name OpenSSH-Server-In-TCP
~~~

If the rule is missing or disabled, create/enable a rule restricted to the Private profile:

~~~powershell
New-NetFirewallRule -Name OpenSSH-Server-In-TCP -DisplayName 'OpenSSH Server (sshd)' -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22 -Profile Private
~~~

Only allow inbound SSH on a trusted Private network. Do not expose port 22 on Public networks or configure router port forwarding for this home file-sharing setup. If a rule already exists, inspect and adjust it rather than creating duplicate rules.

### 5.4 Find the Windows login name and PC address

In PowerShell:

~~~powershell
whoami
$env:USERNAME
ipconfig
~~~

Use the Windows account name for SSH login and the PC's Wi-Fi IPv4 address as `WINDOWS_IP`. Windows SSH authentication uses a Windows account, not the Termux username.

### 5.5 Test the server locally on Windows

~~~powershell
Test-NetConnection -ComputerName localhost -Port 22
~~~

Look for `TcpTestSucceeded : True`. This checks the local TCP listener only. It does not yet verify that the Android device can reach the PC through Wi-Fi.

### 5.6 Connect from Termux to Windows

On Android, check that the OpenSSH client is installed:

~~~fish
pkg install openssh
~~~

Connect to the Windows PC:

~~~fish
ssh WINDOWS_USER@WINDOWS_IP
~~~

Windows OpenSSH normally listens on port 22, so no port option is needed. If the Windows server is configured on another port, specify it with `-p PORT`.

For file transfer, use SFTP:

~~~fish
sftp -P 22 WINDOWS_USER@WINDOWS_IP
~~~

At the SFTP prompt:

~~~sftp
pwd
ls
put report.pdf
get another-file.txt
exit
~~~

- `put report.pdf` uploads the file from the current Termux local directory to the current remote Windows directory.
- `get another-file.txt` downloads from Windows to the current Termux local directory.

SFTP normally starts in the Windows account's configured home directory. Use `pwd` and `ls` to inspect it before transferring. For the first test, transfer a harmless sample file and verify where it appears in Windows File Explorer. Do not assume that the remote starting directory is Downloads or the project directory.

To choose the local Termux folder before upload, use `lcd`:

~~~sftp
lcd ~/storage/downloads
put sample.pdf
~~~

To change the remote folder, use `cd` after confirming the path with `pwd` and `ls`. Windows OpenSSH path presentation can vary with the configured default shell and SFTP subsystem; inspect the actual remote directory rather than guessing a path.

### 5.7 Copy directly with SCP

Upload from Termux to Windows:

~~~fish
scp -P 22 ~/storage/downloads/report.pdf WINDOWS_USER@WINDOWS_IP:.
~~~

Download from Windows to Termux:

~~~fish
scp -P 22 WINDOWS_USER@WINDOWS_IP:another-file.txt ~/storage/downloads/
~~~

These examples use the remote Windows account's default starting directory. Verify the resulting location on Windows. Use SFTP if you need to browse remote directories first.

## 6. Optional — use SSH keys instead of passwords

Password authentication can be used for initial testing, subject to the server's policy. For regular use, configure a separate Ed25519 key for each client device.

### 6.1 Generate a key on the client

For example, on Termux:

~~~fish
mkdir -p ~/.ssh
chmod 700 ~/.ssh
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_windows
~~~

On Windows, generate a key from PowerShell:

~~~powershell
ssh-keygen -t ed25519
~~~

Keep the private key on the device that generated it. Do not copy private keys between devices or publish them.

### 6.2 Install the public key on the destination

The public key is the file ending in `.pub`. Append its contents to the destination account's `authorized_keys` file:

- For a Termux destination: `~/.ssh/authorized_keys` in that Termux account.
- For a standard Windows account: `C:\Users\WINDOWS_USER\.ssh\authorized_keys`, subject to Windows OpenSSH permissions and account type.

Use a secure, already-working authenticated method to transfer the public key. Never overwrite an existing `authorized_keys` file; append the new public key on a new line. Follow the Windows OpenSSH documentation for administrators and special account groups because Windows may use a different authorized-keys file for some accounts.

After installing the public key, open a **new** connection and verify key login before changing or disabling password authentication. Keep the original working session available until the new login is confirmed.

See [SSH keys and trust](ssh-keys.md) for key handling and host-key verification.

## 7. Optional — browse Termux HOME in Windows File Explorer

If the main goal is to work with Termux files through File Explorer, use SSHFS-Win with WinFsp. This is a mounted remote filesystem, not a normal local disk.

### 7.1 Install the Windows components

Install WinFsp and SSHFS-Win from their official releases:

- [WinFsp](https://github.com/winfsp/winfsp/releases)
- [SSHFS-Win](https://github.com/winfsp/sshfs-win/releases)

Follow the installers and restart File Explorer or Windows if requested.

### 7.2 Map a temporary test drive

First make sure `sshd` is running on Android. Then in Windows PowerShell:

~~~powershell
net use X: \\sshfs\PHONE_USER@PHONE_IP!8022
~~~

Replace the placeholders and use an unused drive letter. The `sshfs` UNC prefix maps a path relative to the remote user's home directory. If authentication is requested, use the Termux account credentials or a supported SSH key configuration.

Open This PC and inspect drive X:. Test by creating a harmless test file in a non-sensitive directory, then verify it appears in Termux.

Disconnect the test drive:

~~~powershell
net use X: /delete
~~~

For daily development, consider mounting only `~/projects` rather than all of Termux HOME. Do not expose `~/.ssh`, private backups, credentials or application data to routine Windows access. See [Windows SSHFS integration](windows-integration.md) for additional details and mount troubleshooting.

## 8. Troubleshooting

| Symptom | Likely cause | Checks and next action |
|---|---|---|
| Connection timed out | Wrong address, Wi-Fi isolation, firewall or sleeping device | Confirm both devices are on the same trusted Wi-Fi; re-check the destination IP; inspect the Windows firewall; keep Android awake for the test |
| Connection refused | SSH server is not listening on that port | On Termux run `pgrep -a sshd` and `sshd`; on Windows run `Get-Service sshd` |
| Permission denied | Wrong account, password or public-key setup | Use the username from the destination device; verify the correct public key is in the destination account's `authorized_keys` |
| Host key changed warning | Destination host key changed or address now points to another device | Stop and verify the host fingerprint out-of-band; do not blindly delete the known-host entry |
| SSH works but SFTP fails | SFTP subsystem or server configuration issue | Check the server's OpenSSH configuration and logs; test with a basic SFTP session |
| SFTP connects but file is not where expected | Remote starting directory differs from expectation | Run `pwd` and `ls`; transfer a sample file and verify the actual destination |
| Windows cannot map SSHFS drive | SSHFS-Win/WinFsp, UNC syntax or authentication issue | First prove ordinary SSH/SFTP works; then verify the UNC prefix, port and drive letter |
| Connection stops after phone screen locks | Android background/battery restrictions | Test with screen awake; review Termux battery restrictions and Wi-Fi sleep behaviour |

Useful tests:

On Termux:

~~~fish
pgrep -a sshd
nc -zv 127.0.0.1 8022
~~~

On Windows:

~~~powershell
Get-Service sshd
Test-NetConnection -ComputerName WINDOWS_IP -Port 22
Test-NetConnection -ComputerName PHONE_IP -Port 8022
~~~

The last command tests Windows-to-phone TCP reachability. It does not authenticate the SSH account.

## 9. Security rules for a home file-sharing setup

1. Use SSH/SFTP, not plain FTP, for network file transfers.
2. Keep both devices on a trusted private network.
3. Do not configure router port forwarding for Termux or Windows SSH for this use case.
4. Restrict Windows inbound SSH to the Private firewall profile and trusted network.
5. Keep private keys private; install only public keys on destinations.
6. Verify host fingerprints on first connection and investigate unexpected changes.
7. Do not share `~/.ssh`, `.env`, API keys, tokens, browser profiles or private backups.
8. Avoid simultaneous edits to the same file through a mounted remote directory.
9. Back up important files before bulk copies or synchronisation.
10. Disconnect SSHFS mappings before shutting down the destination or leaving an unstable network.

## 10. Official references

- [Microsoft: OpenSSH for Windows](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse)
- [Microsoft: OpenSSH Server configuration for Windows](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_server_configuration)
- [OpenBSD: ssh manual](https://man.openbsd.org/ssh)
- [OpenBSD: sftp manual](https://man.openbsd.org/sftp)
- [OpenBSD: scp manual](https://man.openbsd.org/scp)
- [SSHFS-Win project and UNC syntax](https://github.com/winfsp/sshfs-win)
- [WinFsp project](https://github.com/winfsp/winfsp)
