# Security guidelines

## Never publish

- SSH private keys
- Passwords and passphrases
- API keys, access tokens and refresh tokens
- Database URLs containing credentials
- .env files
- Cloud credentials
- Browser cookies or session data
- Recovery codes and private certificates
- Personal documents or student data
- Scripts containing embedded credentials

## Keep device-specific and private

- ~/.ssh/config
- ~/.ssh/authorized_keys
- ~/.ssh/known_hosts
- Real LAN IP addresses, hostnames and MAC addresses
- Termux usernames
- ~/.termux app settings
- Scripts containing personal paths or network details

## SSH key controls

Generate a unique Ed25519 key pair on each originating device. Keep each private key on its originating device. Copy only public keys to destination authorized_keys files. Restrict SSH directory and file permissions. Verify host fingerprints on first connection. Investigate unexpected host-key changes. Do not disable password login until key login and recovery have been tested.

## Network controls

Use SSH on trusted networks. Do not expose Termux SSH through router port forwarding. Avoid client-isolation settings that block trusted device communication. Limit Windows Firewall inbound SSH to the trusted Private network. Do not publish router configuration, Wi-Fi credentials or network inventory.

## Backup controls

Manually review portable archives before sharing. Keep private archives private even when encrypted. Treat secret-pattern scans as heuristic only. Metadata may reveal usernames, architecture, Android version and device labels. Never add private keys to the current backup script. Never store an encrypted backup and its passphrase together.

## Public release review

Search for usernames, device paths, LAN addresses, hostnames, MAC addresses, Wi-Fi names, SSH public keys, tokens, passwords, private-key headers, personal documents and student information. Use placeholders such as TERMUX_USERNAME, PHONE_LAN_IP, TABLET_LAN_IP and WINDOWS_HOST.
