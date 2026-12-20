# File sharing between Windows, PHONE and TABLET

> **Important — actual setup:** The established and verified workflow is Windows 11 connecting to PHONE's Termux SSH server on port 8022, then mounting Termux HOME as T: using SSHFS-Win and WinFsp. Windows OpenSSH Server is a separate optional feature; do not install it just to use the existing T: drive. See [the exact Windows integration chapter](windows-integration.md).

This chapter explains the practical file-transfer options. SSH/SFTP is the transport. SSHFS-Win makes a remote Termux directory appear as a Windows drive. Android shared storage passes files between Termux and Android apps.

## Choose the right method

| Requirement | Recommended method |
|---|---|
| Copy a few files securely | SFTP |
| Browse Termux files from Windows Explorer | SSHFS-Win + WinFsp |
| Copy files between PHONE and TABLET | SFTP |
| Move files between Termux and Android apps | ~/storage/shared or ~/storage/downloads |
| Synchronise project folders repeatedly | rsync over SSH, after testing |

All examples use placeholders. Replace them with the destination device's actual Termux username and private LAN address. Never publish real usernames or IP addresses.

## 1. Make files available to Android apps

Enable shared storage once:

~~~fish
termux-setup-storage
~~~

Grant Android's permission, then inspect:

~~~fish
ls -la ~/storage
~~~

Copy a file from Termux HOME to Downloads:

~~~fish
cp ~/path/to/report.pdf ~/storage/downloads/
~~~

Copy a file from Downloads into a Termux project:

~~~fish
mkdir -p ~/projects
cp ~/storage/downloads/source.zip ~/projects/
~~~

This uses Android shared storage. It does not require Wi-Fi or SSH, but it is not a replacement for remote device-to-device transfer.

## 2. Transfer files with SFTP

SFTP works when the destination device's SSH server is running and reachable.

### Connect from Windows PowerShell to PHONE

~~~powershell
sftp -P 8022 TERMUX_USERNAME@PHONE_LAN_IP
~~~

- sftp starts the secure file-transfer client.
- -P 8022 selects the Termux SSH port. SFTP uses uppercase -P.
- TERMUX_USERNAME is the username on PHONE.
- PHONE_LAN_IP is PHONE's current/reserved LAN address.

At the SFTP prompt:

| Command | Meaning |
|---|---|
| pwd | Show remote working directory |
| lpwd | Show local working directory |
| ls | List remote files |
| lls | List local files |
| cd path | Change remote directory |
| lcd path | Change local directory |
| get file | Download remote file to PC |
| put file | Upload local file to remote Termux |
| get -r folder | Download a directory recursively |
| put -r folder | Upload a directory recursively |
| exit | Close the SFTP session |

Download a file from Termux HOME to the current Windows directory:

~~~sftp
pwd
ls
get notes.md
exit
~~~

Upload a local Windows file into remote Termux HOME:

~~~sftp
lcd C:/Users/WindowsUser/Downloads
put sample.zip
exit
~~~

Replace the sample Windows path with the actual path on your PC. Quote paths containing spaces.

### Connect from PHONE to TABLET

Run on PHONE:

~~~fish
sftp -P 8022 TABLET_TERMUX_USERNAME@TABLET_LAN_IP
~~~

Use get to download from TABLET or put to upload from PHONE. Reverse the endpoints to transfer in the other direction.

### One-time copy using SCP

Upload one file from Windows PowerShell:

~~~powershell
scp -P 8022 .\sample.zip TERMUX_USERNAME@PHONE_LAN_IP:~/storage/downloads/
~~~

Download one file:

~~~powershell
scp -P 8022 TERMUX_USERNAME@PHONE_LAN_IP:~/storage/downloads/sample.zip .
~~~

SCP uses uppercase -P for the port. Confirm the remote destination directory exists before uploading.

## 3. Browse Termux as a Windows drive with SSHFS-Win

SSHFS-Win uses WinFsp to expose a remote SSH filesystem to Windows.

### Install the software

Open PowerShell and install SSHFS-Win with WinGet:

~~~powershell
winget install SSHFS-Win.SSHFS-Win
~~~

The package installs SSHFS-Win and its required WinFsp dependency on supported Windows systems. If WinGet is unavailable or installation fails, use the official [WinFsp releases](https://github.com/winfsp/winfsp/releases) and [SSHFS-Win releases](https://github.com/winfsp/sshfs-win/releases) and follow their installation instructions.

After installation, close and reopen File Explorer or sign out/in if the network provider is not immediately available.

### Before mapping

On PHONE, open Termux and check:

~~~fish
pgrep -a sshd
~~~

If the server is not running, start it:

~~~fish
sshd
~~~

Confirm the phone is awake and both devices are on the same trusted Wi-Fi. Verify that Windows can reach the phone's address and port.

### Map PHONE HOME using File Explorer

1. Open File Explorer.
2. Select This PC.
3. Select the three-dot menu, then Map network drive (the exact menu position varies by Windows version).
4. Choose a free drive letter. Use a temporary unused letter for the first test if another script already manages your normal drive.
5. Enter this UNC path, replacing the placeholders:

~~~text
\\sshfs\TERMUX_USERNAME@PHONE_LAN_IP!8022
~~~

6. Finish the wizard.
7. Enter the remote SSH credentials when prompted.
8. The Termux home directory should appear as a mapped drive.

The UNC structure is:

~~~text
\\sshfs\REMOTE_USER@HOST!PORT\REMOTE_PATH
~~~

- REMOTE_USER is the Termux username on the destination.
- HOST is the destination LAN address or resolvable hostname.
- PORT is optional; use !8022 for the typical Termux SSH port.
- REMOTE_PATH is optional and is relative to the remote user's home directory when using the sshfs prefix.

### Map using PowerShell

Run in a normal PowerShell session after installing SSHFS-Win:

~~~powershell
net use X: \\sshfs\TERMUX_USERNAME@PHONE_LAN_IP!8022
~~~

This maps the remote home directory as X:. Replace X: with an unused drive letter. Do not overwrite a drive letter used by an existing mount script or scheduled task.

Inspect mapped drives:

~~~powershell
net use
~~~

Disconnect the test mapping:

~~~powershell
net use X: /delete
~~~

Disconnecting removes the Windows mapping; it does not delete remote files. Wait for file transfers and editors to finish before disconnecting.

### Mount only a projects directory

If ~/projects exists on PHONE, map only that directory:

~~~text
\\sshfs\TERMUX_USERNAME@PHONE_LAN_IP!8022\projects
~~~

With the sshfs prefix, the path is relative to the remote user's home directory. This is safer for routine work than exposing the whole HOME directory. Do not mount ~/.ssh or other sensitive directories for everyday access.

### Authentication and key limitations

SSHFS-Win has multiple UNC prefixes:

- sshfs maps the remote user's home-relative path.
- sshfs.r maps a path relative to the remote filesystem root.
- sshfs.k uses the Windows user's default %USERPROFILE%/.ssh/id_rsa key.
- sshfs.kr combines root-relative paths with that key mode.

The documented sshfs.k and sshfs.kr modes have limitations: the default key is id_rsa and passphrase-protected keys are not supported by that mode. To use another key, SSHFS-Win documents defining a host alias and IdentityFile in the Windows SSH config; follow its current README carefully. Do not assume that every Windows OpenSSH key configuration automatically works with every SSHFS-Win prefix.

First test ordinary SSH from PowerShell using the same destination account. Resolve SSH authentication before troubleshooting drive mapping.

## 4. Synchronise project folders with rsync

For repeated folder synchronisation, rsync can transfer changed data. Install it on both endpoints where supported and test with a small directory first.

Example from PHONE to TABLET:

~~~fish
rsync -av --progress -e "ssh -p 8022" ~/projects/ TABLET_TERMUX_USERNAME@TABLET_LAN_IP:~/projects/
~~~

This copies the contents of PHONE's ~/projects/ into TABLET's ~/projects/. The trailing slash means copy the contents of the source directory. The command does not delete destination-only files because --delete is not used.

Do not add --delete unless you explicitly want destination files absent from the source to be removed.

## 5. File-sharing safety rules

- Share only directories that need to be shared.
- Do not expose ~/.ssh, .env, credentials, browser profiles or private backups.
- Avoid editing the same project file simultaneously from two devices.
- Close editors and wait for transfers to finish before disconnecting a mount.
- Keep a backup before bulk synchronisation.
- Treat a mapped drive as remote storage, not as a local disk; network loss can interrupt writes.
- Use trusted Wi-Fi. Do not expose Termux SSH with router port forwarding.

## Troubleshooting

| Symptom | Likely layer | What to check |
|---|---|---|
| Connection timed out | Network/server | PHONE awake, same Wi-Fi, correct IP/port, no client isolation |
| Connection refused | Server/port | Start sshd, confirm port 8022 |
| Permission denied | Authentication | Username, public key, authorized_keys, file permissions |
| SFTP login works but folder is empty | Remote path | Run pwd and ls -la; check target directory |
| Drive mapping fails but SSH works | SSHFS/WinFsp | UNC syntax, port suffix, drive-letter conflict, WinFsp network provider |
| Drive disappears after idle | Background/network | Android battery management, Wi-Fi sleep, SSHFS keepalive settings |

## References

- [SSHFS-Win official README and UNC syntax](https://github.com/winfsp/sshfs-win)
- [WinFsp project](https://github.com/winfsp/winfsp)
- [OpenSSH SFTP manual](https://man.openbsd.org/sftp)

## 6. Optional: access Windows files from Termux (Android → Windows)

The earlier SSHFS section covers the established direction: Windows browsing Termux. To initiate a connection in the opposite direction, Windows must separately run its own OpenSSH **server**. This is optional and is not part of the verified T: drive setup. Windows OpenSSH Client alone is not enough.

This creates two independent SSH endpoints:

| Device | SSH role | Typical port |
|---|---|---:|
| Android PHONE / TABLET | OpenSSH server in Termux | 8022 |
| Windows 11 PC | OpenSSH Server service | 22 |

You can initiate transfers from either side. The destination device must be running its SSH server.

### 6.1 Install OpenSSH Server on Windows 11

Open **PowerShell as Administrator** on Windows. First inspect the optional capability:

~~~powershell
Get-WindowsCapability -Online | Where-Object Name -like 'OpenSSH.Server*'
~~~

If the state is NotPresent, install it:

~~~powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
~~~

The command installs the Windows OpenSSH Server optional feature. It does not install a third-party SSH server.

Start the service and configure it to start automatically:

~~~powershell
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
Get-Service sshd
~~~

Get-Service should show the service as Running. If installation or service startup fails, inspect the Windows OpenSSH event logs and optional-feature installation status before changing firewall rules.

### 6.2 Allow SSH only on trusted networks

Windows normally creates an inbound firewall rule named OpenSSH-Server-In-TCP during installation. Inspect it:

~~~powershell
Get-NetFirewallRule -Name OpenSSH-Server-In-TCP
~~~

For a home/local network, keep the rule enabled only for the **Private** profile and restrict its remote address scope to the local subnet where practical:

~~~powershell
Set-NetFirewallRule -Name OpenSSH-Server-In-TCP -Profile Private
Set-NetFirewallRule -Name OpenSSH-Server-In-TCP -RemoteAddress LocalSubnet
~~~

These commands restrict the existing rule; they do not make SSH reachable from the public internet. Confirm that the Wi-Fi/Ethernet network is classified as Private only when it is trusted. Do not enable router port forwarding for this setup.

If the firewall rule does not exist, inspect the OpenSSH installation and service first rather than creating multiple overlapping rules.

### 6.3 Find the Windows PC address and account

On Windows PowerShell:

~~~powershell
ipconfig
whoami
~~~

Find the IPv4 address of the active Wi-Fi or Ethernet adapter. whoami prints the Windows account name in DOMAIN\user or COMPUTER\user form. Use the account name accepted by OpenSSH on this PC; do not assume it is the same as the Termux username.

The PC's LAN address may change when DHCP leases renew. Create a DHCP reservation in the router if you need a stable address. Do not publish your actual LAN address or Windows username in public documentation.

### 6.4 Test Windows SSH from Termux

On PHONE or TABLET, make sure the OpenSSH client is installed:

~~~fish
pkg install openssh
~~~

Connect to the Windows PC:

~~~fish
ssh WINDOWS_USERNAME@WINDOWS_LAN_IP
~~~

Windows OpenSSH normally listens on TCP port 22, so no custom port is needed in this command. On first connection, verify the host-key fingerprint using a trusted method before accepting it. Then authenticate with the Windows account credentials or a configured SSH key.

If login succeeds, you have a remote shell on Windows. Type exit to disconnect.

### 6.5 Transfer files with SFTP from Termux to Windows

Start an SFTP session from PHONE:

~~~fish
sftp WINDOWS_USERNAME@WINDOWS_LAN_IP
~~~

At the SFTP prompt, use:

| Command | Purpose |
|---|---|
| pwd | Show current remote Windows directory |
| lpwd | Show current local Termux directory |
| ls | List remote Windows directory |
| lls | List local Termux directory |
| cd path | Change remote Windows directory |
| lcd path | Change local Termux directory |
| put file.txt | Upload from Termux to Windows |
| get file.txt | Download from Windows to Termux |
| put -r folder | Upload a directory |
| get -r folder | Download a directory |
| exit | Close SFTP |

Start with pwd and ls to discover the remote starting directory exposed by Windows OpenSSH. Navigate with cd to a directory that the Windows account is allowed to access. Use lcd to select the local Termux source or destination directory.

Example: upload a Termux file from the current local directory:

~~~sftp
lpwd
put report.txt
exit
~~~

Example: download a file from the current remote Windows directory:

~~~sftp
get document.pdf
exit
~~~

For files in Termux shared Downloads, first select the local directory:

~~~sftp
lcd /data/data/com.termux/files/home/storage/downloads
put report.pdf
~~~

The remote Windows account must have write permission to the selected destination. Do not assume that every Windows drive or protected directory is writable.

### 6.6 Use SCP for one-off transfers

From Termux, upload a file to the Windows account's remote starting directory:

~~~fish
scp ~/storage/downloads/report.pdf WINDOWS_USERNAME@WINDOWS_LAN_IP:
~~~

Download a file from the remote starting directory into the current Termux directory:

~~~fish
scp WINDOWS_USERNAME@WINDOWS_LAN_IP:document.pdf .
~~~

The colon after the host separates the remote path from the host name. A blank path after the colon means the remote account's default starting directory. For complex Windows paths, spaces, or drive-letter paths, use an interactive SFTP session and navigate with cd rather than guessing path syntax.

### 6.7 Configure SSH key authentication (recommended)

Generate a separate client key on the Android device that will connect to Windows:

~~~fish
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_windows_pc
~~~

This creates a private key and a .pub public-key file. Keep the private key on Android. Transfer only the public key to the Windows account and configure it in the Windows OpenSSH authorized-keys location.

For a standard Windows account, the per-user authorized-keys file is normally:

~~~text
C:\Users\WINDOWS_USERNAME\.ssh\authorized_keys
~~~

For a member of the local Administrators group, Windows OpenSSH may use the administrators' shared authorized-keys file instead:

~~~text
C:\ProgramData\ssh\administrators_authorized_keys
~~~

The active configuration is controlled by C:\ProgramData\ssh\sshd_config. Check its Match Group administrators section before choosing the authorized-keys location. Follow Microsoft's current OpenSSH documentation for the required Windows ACL permissions; Unix chmod commands do not apply to NTFS ACLs.

After installing the public key, test key login from Termux in a new session:

~~~fish
ssh -i ~/.ssh/id_ed25519_windows_pc WINDOWS_USERNAME@WINDOWS_LAN_IP
~~~

Do not disable password authentication until key login is confirmed and you have a recovery path. Never copy the Android private key into Windows or publish either private key.

### 6.8 Windows → Android and Android → Windows quick reference

| Direction | Initiate from | Command |
|---|---|---|
| Windows → PHONE | Windows PowerShell | sftp -P 8022 TERMUX_USER@PHONE_IP |
| PHONE → Windows | Termux Fish | sftp WINDOWS_USER@PC_IP |
| Windows → TABLET | Windows PowerShell | sftp -P 8022 TABLET_USER@TABLET_IP |
| TABLET → Windows | Termux Fish | sftp WINDOWS_USER@PC_IP |
| PHONE → TABLET | Termux Fish | sftp -P 8022 TABLET_USER@TABLET_IP |

The SFTP client always initiates the connection; the device named after the @ must be running its SSH server. For Windows-to-Android, use port 8022. For Android-to-Windows, use the Windows OpenSSH port (normally 22).

### 6.9 Troubleshooting Android → Windows

| Symptom | Check |
|---|---|
| Connection timed out | Windows PC awake, correct LAN IP, same trusted LAN, Private firewall profile, local subnet scope |
| Connection refused | OpenSSH Server installed and sshd service running; confirm TCP port 22 |
| Permission denied | Correct Windows account, password/key setup, authorized-keys location and NTFS ACLs |
| SSH works but SFTP fails | Check Windows OpenSSH SFTP subsystem configuration and event logs |
| Upload permission denied | Navigate to a directory writable by the Windows account; avoid protected system folders |
| Works on one Wi-Fi but not another | Guest Wi-Fi or access-point/client isolation may block device-to-device traffic |

Useful Windows checks (run in elevated PowerShell where required):

~~~powershell
Get-Service sshd
Get-NetTCPConnection -State Listen -LocalPort 22
Get-NetFirewallRule -Name OpenSSH-Server-In-TCP
~~~

These distinguish service, listening-socket, and firewall-rule problems. A successful service status alone does not prove that another device can reach the PC.

## 7. Security model for two-way SSH

- Each device has its own SSH host identity and its own client key pair. Do not reuse one private key across PHONE, TABLET and PC.
- Install only public keys on destination accounts.
- Verify host-key fingerprints on first connection and investigate unexpected changes.
- Restrict Windows inbound SSH to trusted Private networks and the local subnet.
- Do not expose port 22 or 8022 through router port forwarding.
- Use a standard Windows account with access only to the folders needed for file exchange; avoid running routine file transfers as Administrator.
- Keep private keys, .env files, tokens, passwords, and private backups out of shared folders and public archives.
- SFTP/SSHFS provides encrypted transport, but it does not make a broadly shared directory safe. Review directory permissions and access before sharing.
