# File sharing between Windows, PHONE and TABLET

This chapter explains the practical file-transfer options. SSH/SFTP is the transport. SSHFS-Win makes a remote Termux directory appear as a Windows drive. Android shared storage is useful for passing files between Termux and Android apps.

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
| get file | Download remote file to the PC |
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

SSHFS-Win uses WinFsp to expose a remote SSH filesystem to Windows. Install WinFsp first, then SSHFS-Win. See the official links in References.

### Map PHONE HOME using File Explorer

1. Confirm PHONE is awake and Termux is open.
2. Confirm sshd is running on PHONE.
3. On Windows, open File Explorer → This PC → Map network drive.
4. Choose an unused drive letter. Do not choose a letter already used by an existing mount.
5. Enter this UNC path, replacing the placeholders:

~~~text
\\sshfs\TERMUX_USERNAME@PHONE_LAN_IP!8022
~~~

6. Finish the wizard and complete the SSH authentication prompt.
7. The remote Termux home directory should appear as the mapped drive.

The !8022 suffix selects the non-default SSH port. The remote username is the Termux username on PHONE.

### Map using PowerShell

Run in a normal PowerShell session after WinFsp and SSHFS-Win are installed:

~~~powershell
net use T: \\sshfs\TERMUX_USERNAME@PHONE_LAN_IP!8022
~~~

This maps the remote SSH home directory as drive T:. Use another unused drive letter if T: is occupied. Do not run this alongside an existing script that already owns T:.

Inspect mapped network drives:

~~~powershell
net use
~~~

Disconnect the mapping:

~~~powershell
net use T: /delete
~~~

Disconnecting the drive removes the Windows mapping; it does not delete remote files. Do not disconnect during an active copy or editor operation.

### Mount a narrower directory

For routine development, consider mounting only a working directory rather than the entire Termux HOME. SSHFS-Win supports a remote path suffix. For example, if a projects directory exists under Termux HOME:

~~~text
\\sshfs\TERMUX_USERNAME@PHONE_LAN_IP!8022\projects
~~~

This reduces accidental exposure of private configuration directories such as .ssh. Confirm the remote path exists before mapping it.

### Authentication note

SSHFS-Win supports several UNC prefixes and key-handling modes. Do not switch prefixes blindly. First make a normal SSH connection from Windows using the same account and verify which key is being offered. See the SSHFS-Win documentation for the precise behaviour of sshfs, sshfs.k and related prefixes.

## 4. Synchronise project folders with rsync

For repeated folder synchronisation, rsync can transfer changed data. Install it on both endpoints where supported and test with a small directory first.

Example from PHONE to TABLET:

~~~fish
rsync -av --progress -e "ssh -p 8022" ~/projects/ TABLET_TERMUX_USERNAME@TABLET_LAN_IP:~/projects/
~~~

This copies the contents of PHONE's ~/projects/ into TABLET's ~/projects/. The trailing slash means copy the contents of the source directory. The command does not delete destination-only files because --delete is not used.

Do not add --delete unless you explicitly want destination files that are absent from the source to be removed.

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
| Drive mapping fails but SSH works | SSHFS/WinFsp | UNC syntax, port suffix, drive-letter conflict, WinFsp |
| Drive disappears after idle | Background/network | Android battery management, Wi-Fi sleep, SSHFS keepalive |

## References

- [SSHFS-Win official README and UNC syntax](https://github.com/winfsp/sshfs-win)
- [WinFsp project](https://github.com/winfsp/winfsp)
- [OpenSSH SFTP manual](https://man.openbsd.org/sftp)
