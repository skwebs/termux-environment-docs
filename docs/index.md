# Termux Environment Documentation

This manual describes a multi-device development environment built around Termux on Android and Windows 11. It covers shell configuration, terminal editing, SSH/SFTP connectivity, Windows file access, backup design and security boundaries.

## Environment at a glance

| Device | Environment | Intended SSH role |
|---|---|---|
| Windows PC | Windows 11 | SSH client and server |
| Android phone | Termux | SSH client and server |
| Android tablet | Termux | SSH client and server |

The devices are intended to communicate over a trusted local Wi-Fi network. The PHONE configuration is based on a portable archive captured on 20 December 2026. Tablet and Windows-specific settings are not all verified.

## Documentation status

- **Observed** — present in the uploaded PHONE archive.
- **Previously established** — described as an existing workflow, but current source files were not included in the archive.
- **Design** — recommended or agreed architecture, not proof of a live setting.
- **Needs inspection** — exact current configuration has not been collected.

## Start here

1. [System architecture](architecture.md)
2. [PHONE environment](phone-environment.md)
3. [Fish shell](fish-shell.md)
4. [SSH and SFTP](ssh-sftp.md)
5. [Windows integration](windows-integration.md)
6. [Backup and restore](backup-restore.md)
7. [Security guidelines](security.md)

## Public documentation security

Use placeholders instead of real usernames, IP addresses, hostnames, SSH configuration, public-key trust lists, credentials or personal data. Never upload private SSH keys, .env files, passwords, tokens, recovery codes or unencrypted private backups.
