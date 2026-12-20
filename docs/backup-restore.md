# Backup and restore

## Modes

| Command | Purpose | Sharing policy |
|---|---|---|
| backup | Portable configuration archive | Manually review before sharing |
| backup private | Encrypted device-specific archive | Keep private; do not publish |

The current script deliberately excludes SSH private keys.

## Portable mode allowlist

- .config/fish/config.fish
- .config/micro/settings.json, if present
- .config/micro/bindings.json, if present
- Installed package inventory
- Basic environment metadata

It excludes SSH configuration, authorized_keys, private keys, Fish universal variables, shell history, Micro transient data, Termux device settings, arbitrary scripts, projects and personal documents.

!!! warning "Metadata can identify a device"
    The original script writes the output of whoami into metadata/device-info.txt. This reveals a device-specific Termux username. Review and redact metadata before sharing any generated archive.

## Private mode

Private mode copies selected device-specific settings, Fish configuration, Micro settings, SSH client config, authorized_keys, selected Termux settings and scripts. It does not collect SSH private keys. The staged TAR.GZ is encrypted using OpenSSL AES-256-CBC and PBKDF2. Keep the passphrase separately in a password manager.

## Install the script

~~~fish
mkdir -p ~/scripts
cp ~/storage/downloads/backup-termux.sh ~/scripts/backup-termux.sh
chmod 700 ~/scripts/backup-termux.sh
~~~

The first command creates the scripts directory. The second copies the script from Android Downloads. The third restricts file access to the Termux account.

## Fish shortcut

Add to ~/.config/fish/config.fish:

~~~fish
function backup
    bash ~/scripts/backup-termux.sh $argv
end
~~~

Reload:

~~~fish
source ~/.config/fish/config.fish
~~~

The function forwards arguments to Bash. backup selects portable mode; backup private selects encrypted mode.

## Run and inspect

~~~fish
backup
tar -tzf /path/to/portable-config.tar.gz
~~~

Replace the archive path placeholder with the actual output path. Inspect archive contents and metadata before sharing. The secret scan is heuristic and cannot guarantee detection of every credential.

Private backup:

~~~fish
backup private
~~~

Choose a strong passphrase when prompted and store it separately.

## Tablet label

For the current Fish session:

~~~fish
set -gx DEVICE_LABEL TABLET
~~~

For persistent use, add this to TABLET's Fish configuration. On PHONE use PHONE. The label affects backup folder naming only, not Android hostname or SSH identity.

## Restore principles

This is a configuration backup, not a complete Termux system image. Install Termux from a trusted source, update package metadata, install required packages selectively, install Fish and Micro, restore reviewed settings, inspect Termux app settings separately, generate a new SSH key pair for a new device, install only its public key on destination servers, test SSH/SFTP and configure Windows mounting only after Termux SSH works.

Do not extract a PHONE archive over TABLET HOME without reviewing device-specific paths and key relationships. Decrypt private archives only into Termux private app storage. Flash storage means shred cannot guarantee physical erasure.
