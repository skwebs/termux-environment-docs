# PHONE environment: observed snapshot

The following values were observed in the uploaded PHONE portable configuration archive captured on 20 December 2026. They describe that snapshot, not the tablet.

| Item | Observed value |
|---|---|
| Platform | Android / Termux |
| Android version | 16 |
| Architecture | aarch64 |
| Termux username | Redacted from public documentation |
| Shell | Fish |
| Fish | 4.8.0 |
| Micro | 2.0.15 |
| OpenSSH package | 10.3p1 |
| Node.js LTS | 24.17.0 |
| PHP | 8.5.1 |
| Python | 3.13.13 |
| PostgreSQL | 18.2 |

The actual Termux username and device-specific filesystem paths are deliberately omitted.

## Snapshot contents

- .config/fish/config.fish
- .config/micro/settings.json
- .config/micro/bindings.json
- metadata/device-info.txt
- metadata/packages.txt
- README.txt

This is a curated configuration snapshot, not a complete Termux system image.

## Important distinction

PHONE is the only device whose configuration is directly observed from the supplied archive. TABLET Fish configuration, package versions, username, Android version and Termux app preferences require direct inspection.
