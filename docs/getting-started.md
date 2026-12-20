# Getting started: build the three-device environment

This chapter is a practical setup path for a Windows 11 PC, an Android phone running Termux (PHONE), and an Android tablet running Termux (TABLET). It separates first-time setup from optional automation.

## 1. Understand the roles

| Device | SSH client | SSH server | Intended port |
|---|---|---|---:|
| Windows PC | Yes | Optional (not part of the established T: mount) | 22 if enabled |
| PHONE (Termux) | Yes | Yes | 8022 |
| TABLET (Termux) | Yes | Yes | 8022 |

A client starts a connection. A server receives it. The server must be running on the destination device, and the network must permit the connection.

## 2. Connect devices to one trusted Wi-Fi network

Connect all three devices to the same trusted private Wi-Fi. Avoid guest Wi-Fi because routers often isolate guest devices.

In the router, create DHCP reservations for the PC, PHONE and TABLET if supported. A reservation makes each device's local IP predictable while the router continues to manage addresses.

Do not use example addresses from this manual as real addresses. Find each device's actual address on the device/router and keep the real inventory private.

## 3. Prepare Termux on PHONE and TABLET

Install Termux from a trusted distribution source. Open it and refresh package metadata:

~~~bash
pkg update
pkg upgrade
~~~

Review package changes before confirming. Install the selected base tools:

~~~bash
pkg install fish micro openssh openssh-sftp-server git rsync
~~~

This installs the shell, editor, SSH/SFTP components, Git and optional file synchronisation tool. Install only what the device needs; package availability can vary by repository state.

Enable shared storage if you need to exchange files with Android Downloads/shared storage:

~~~bash
termux-setup-storage
~~~

Approve Android's permission prompt and verify:

~~~bash
ls -la ~/storage
~~~

## 4. Select Fish as the interactive shell

Check Fish:

~~~fish
fish --version
which fish
~~~

If Fish is installed and you want it as the login shell:

~~~fish
chsh -s "$(which fish)"
~~~

Close and reopen the Termux session, then verify:

~~~fish
echo $SHELL
status is-interactive
~~~

The first command displays the configured shell path. The second succeeds when the current Fish session is interactive.

## 5. Configure Fish and Micro

Edit Fish using Micro:

~~~fish
mkdir -p ~/.config/fish
micro ~/.config/fish/config.fish
~~~

Use [Fish shell](fish-shell.md) as the configuration reference. Do not assume PHONE and TABLET configurations are identical. Validate before reloading:

~~~fish
fish -n ~/.config/fish/config.fish
source ~/.config/fish/config.fish
~~~

See [Micro editor](micro-editor.md) for its settings.

## 6. Enable SSH on Termux

~~~fish
sshd
pgrep -a sshd
~~~

The first command starts the server. The second lists SSH processes. Termux commonly uses port 8022; verify the actual port and test it before configuring clients.

The documented PHONE configuration starts sshd when an interactive Fish session opens. This is not Android boot startup. Android may suspend background processes.

## 7. Prepare Windows

Open PowerShell and check for the OpenSSH client:

~~~powershell
Get-Command ssh, sftp
~~~

Windows OpenSSH Client is used to connect to Termux. Windows OpenSSH Server is optional and is needed only if PHONE or TABLET must initiate SSH/SFTP connections into Windows; it is not required for the established T: mount. If you need that optional reverse direction, follow [Windows OpenSSH server setup](windows-ssh-server.md) and limit inbound firewall access to trusted networks.

The established setup uses WinFsp + SSHFS-Win to mount PHONE's Termux HOME as T:. Follow [Windows integration](windows-integration.md) for the recorded settings, validation sequence and existing automation notes.

## 8. Configure SSH trust and test transfer

Generate a separate Ed25519 key pair on each client device. Install only its public key on the destination. Follow [SSH keys and trust](ssh-keys.md).

Then transfer a harmless test file using [File sharing and transfer](file-sharing.md).

## 9. Back up configuration

Follow [Backup and restore](backup-restore.md). Inspect portable archives before sharing. Keep encrypted private archives and their passphrases separate.

## Recommended first successful setup order

1. PHONE connects to TABLET over SSH.
2. TABLET connects to PHONE over SSH.
3. Windows connects to PHONE and TABLET over SSH/SFTP.
4. PHONE and TABLET connect to Windows if Windows OpenSSH Server is enabled.
5. Windows Explorer mounts a Termux directory through SSHFS-Win.
6. Configure automatic mounting only after manual mounting is reliable.
