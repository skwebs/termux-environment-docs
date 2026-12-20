# Known limitations and unverified configuration

The documentation distinguishes the observed PHONE snapshot from the wider three-device design.

The following settings were not included in the uploaded portable archive and must not be described as verified:

- Complete Termux app GUI preferences and appearance.
- Current ~/.termux/termux.properties.
- TABLET Fish configuration and package inventory.
- TABLET Termux username and Android version.
- Actual SSH client configuration and listening port on each device.
- SSH public-key trust relationships.
- Windows OpenSSH Server configuration and firewall rule.
- Windows SSHFS-Win PowerShell mount script.
- Windows Scheduled Task configuration and XML.
- Router DHCP reservations and client-isolation settings.

The portable archive is a curated settings snapshot, not a full Termux image. It does not contain package binaries or all user data.

The current two-mode backup script writes the Termux username into metadata. Redact that value before sharing a generated portable archive. Its secret-pattern scan can miss credentials and is not a substitute for human review.

To document a setting as observed, collect its current configuration from the actual device, remove secrets and unique identifiers, then update the relevant section with date and device label. Never infer TABLET or Windows settings from the PHONE archive.
