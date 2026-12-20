# Termux Environment Documentation

A practical, step-by-step manual for using Termux on Android and sharing files securely with a Windows PC and another Android device.

## What this manual helps you do

- Understand how the Windows PC, PHONE and TABLET connect.
- Set up Termux, Fish and Micro.
- Start and configure SSH/SFTP on Android.
- Connect Windows to Termux and transfer files.
- Browse a Termux directory in Windows File Explorer using SSHFS-Win.
- Share files between PHONE and TABLET.
- Back up configuration without exposing sensitive data.
- Troubleshoot common connection and file-transfer failures.

## Start with the complete setup path

**New to this environment?** Follow [Getting started](getting-started.md) in order. It takes you from preparing the devices to making the first SSH connection and transferring a test file.

## Choose a topic

| If you want to… | Read |
|---|---|
| Understand the three-device design | [System architecture](architecture.md) |
| Configure the PHONE's actual Fish setup | [Fish shell](fish-shell.md) |
| Understand Micro editor settings | [Micro editor](micro-editor.md) |
| Connect using SSH or SFTP | [SSH and SFTP](ssh-sftp.md) |
| Set up key-based authentication | [SSH keys and trust](ssh-keys.md) |
| Transfer files or map a Windows drive | [File sharing](file-sharing.md) |
| Make Windows accept SSH connections | [Windows SSH server](windows-ssh-server.md) |
| Back up and restore Termux configuration | [Backup and restore](backup-restore.md) |
| Protect private data | [Security guidelines](security.md) |

## Devices covered

| Device | Environment | Role |
|---|---|---|
| Windows PC | Windows 11 | Desktop, SSH client/server, remote file access |
| PHONE | Android + Termux | Primary mobile environment |
| TABLET | Android + Termux | Secondary mobile environment |

## Evidence and accuracy

- **Observed** means present in the uploaded PHONE archive captured on 20 December 2026.
- **Previously established** means described as an existing workflow, but the exact current source file was not included in the archive.
- **Design** means recommended architecture, not proof of a live setting.
- **Needs inspection** means the exact configuration has not been collected.

The PHONE snapshot is not automatically applicable to TABLET or Windows. Unverified settings are identified instead of guessed.

## Public documentation security

This repository is public. Real usernames, LAN addresses, hostnames, SSH trust data and personal information are replaced with placeholders. Never publish private keys, passwords, tokens, recovery codes, .env files or unencrypted private backups.

## Reading and sharing

The website provides navigation, search and copy buttons on code blocks. Open a chapter, use the copy icon on a command block, and paste the command into the terminal specified by that chapter. Always read the explanation and check whether a command is intended for Fish, Bash or Windows PowerShell before running it.
