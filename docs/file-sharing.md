# File sharing between Windows, PHONE and TABLET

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
