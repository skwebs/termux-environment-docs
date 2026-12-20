# Termux backup and restore: portable and private modes

The Termux backup utility has two modes. They serve different purposes and must not be confused.

| Command | Archive type | Intended use |
|---|---|---|
| backup | Portable TAR.GZ | Inspect, then share selected non-sensitive configuration |
| backup private | Encrypted TAR.GZ.enc | Keep a device-specific copy for private recovery |

The current script deliberately excludes SSH private keys. Neither mode is a complete Android or Termux system image.

## 1. Understand what each mode includes

### Portable mode

The script uses an explicit allowlist:

- ~/.config/fish/config.fish
- ~/.config/micro/settings.json, if present
- ~/.config/micro/bindings.json, if present
- Installed package inventory
- Basic device/environment metadata
- README describing the archive

It excludes .ssh, Termux app settings, shell history, Fish universal variables, Micro transient data, arbitrary scripts, projects and personal documents.

**Important metadata warning:** the current script writes the output of whoami into metadata/device-info.txt. That reveals the device-specific Termux username. Therefore, the generated portable archive is not automatically safe to publish. Inspect and redact metadata before sharing it.

### Private encrypted mode

The script copies selected device-specific configuration:

- Fish configuration directory
- Micro settings and bindings
- .ssh/config
- .ssh/authorized_keys
- Selected .termux/termux.properties and .termux/boot content, if present
- ~/scripts
- Package inventory and metadata

It does not collect private SSH keys. The archive may still contain network details, trusted public keys, scripts and personal paths. OpenSSL encrypts the staged TAR.GZ using AES-256-CBC and PBKDF2. Keep the passphrase in a password manager, separately from the encrypted archive.

## 2. Install the backup script on PHONE

Download the reviewed backup-termux.sh script to Android Downloads. In Termux, make sure shared storage is enabled:

~~~fish
termux-setup-storage
~~~

Create a private scripts directory and install the file:

~~~fish
mkdir -p ~/scripts
cp ~/storage/downloads/backup-termux.sh ~/scripts/backup-termux.sh
chmod 700 ~/scripts/backup-termux.sh
~~~

What each command does:

- mkdir -p creates ~/scripts if it does not exist.
- cp copies the downloaded script into Termux's private home.
- chmod 700 grants read/write/execute permission only to the Termux account.

Verify:

~~~fish
ls -l ~/scripts/backup-termux.sh
~~~

The permissions should be restricted to the owner, typically shown as -rwx------.

## 3. Add the Fish shortcut without replacing existing configuration

First inspect the current function:

~~~fish
type -a backup
~~~

If it does not exist, append only this function:

~~~fish
cat >> ~/.config/fish/config.fish <<'FISH'

# Termux two-mode backup shortcut
function backup
    bash ~/scripts/backup-termux.sh $argv
end
FISH
~~~

This appends a small block to the end of config.fish. It does not replace the prompt, aliases or SSH startup configuration. $argv forwards arguments from Fish to the Bash script.

If a backup function already exists, do not append a duplicate. Open the file in Micro:

~~~fish
micro ~/.config/fish/config.fish
~~~

Find the existing function and make sure its body calls:

~~~fish
bash ~/scripts/backup-termux.sh $argv
~~~

Save, validate and reload:

~~~fish
fish -n ~/.config/fish/config.fish
source ~/.config/fish/config.fish
type -a backup
~~~

## 4. Set a device label

The script reads DEVICE_LABEL from the environment. It defaults to PHONE if the variable is not set.

For the current PHONE Fish session:

~~~fish
set -gx DEVICE_LABEL PHONE
~~~

For TABLET:

~~~fish
set -gx DEVICE_LABEL TABLET
~~~

To make the label persistent, add the appropriate line to that device's Fish config. The label changes the backup directory name only. It does not change Android's hostname, SSH username or SSH key identity.

## 5. Create a portable archive

Run:

~~~fish
backup
~~~

The script creates a timestamped directory under:

~~~text
~/storage/shared/Termux-Backup/
~~~

A typical directory name has this pattern:

~~~text
PHONE_portable_YYYY-MM-DD_HH-MM-SS/
~~~

Inside it, the portable archive is named portable-config.tar.gz.

The script scans selected config files for common secret patterns. If it detects a possible match, it asks for explicit confirmation. This scan is heuristic; it cannot guarantee that every credential or private value will be found.

## 6. Inspect the archive before sharing

Find the latest PHONE portable archive:

~~~fish
set latest (ls -td ~/storage/shared/Termux-Backup/PHONE_portable_* | head -n 1)
~~~

Inspect the archive listing:

~~~fish
tar -tzf "$latest/portable-config.tar.gz"
~~~

Extract it into a temporary directory for human review:

~~~fish
set review_dir (mktemp -d)
tar -xzf "$latest/portable-config.tar.gz" -C "$review_dir"
~~~

Inspect metadata and configuration:

~~~fish
micro "$review_dir/metadata/device-info.txt"
micro "$review_dir/.config/fish/config.fish"
~~~

The first file includes the Termux username in the current script's output. Replace it with a neutral placeholder before sharing. Search the extracted files for secrets and private details. Delete the temporary review directory when finished:

~~~fish
rm -rf "$review_dir"
~~~

Only share the archive after reviewing its contents. A filename containing the word portable does not mean the contents are automatically public-safe.

## 7. Create an encrypted private archive

Run:

~~~fish
backup private
~~~

OpenSSL prompts for a passphrase. Choose a strong unique passphrase and store it in a password manager. Do not save the passphrase beside the encrypted file, in shell history or in the same shared folder.

The output is stored in a timestamped directory under ~/storage/shared/Termux-Backup/ and has the filename private-config.tar.gz.enc.

The script creates a temporary plaintext TAR.GZ in a private temporary directory and removes the working directory when it exits. Do not interrupt the process during encryption.

## 8. Restore safely

This is a configuration backup, not a complete Termux image. It does not restore Android app data, package binaries, all installed package state or private SSH identities.

Recommended restore order:

1. Install Termux from a trusted distribution source.
2. Open Termux and update package metadata.
3. Install required packages selectively from the package inventory.
4. Install Fish and Micro.
5. Restore reviewed Fish and Micro configuration.
6. Inspect Termux app-level settings separately.
7. Generate a new SSH key pair for a new device.
8. Install only the new device's public key on destination devices.
9. Test SSH and SFTP in both directions.
10. Reconfigure Windows mounts only after manual SSH access works.

Do not extract a PHONE archive over TABLET HOME without reviewing each path and key relationship. Do not restore .ssh/authorized_keys blindly; it controls who is trusted to connect to that device.

## 9. Restore an encrypted archive: safe workflow

Decrypt only into Termux private app storage, not Android shared storage. First copy the encrypted archive into a private directory under HOME. Use OpenSSL interactively so the passphrase is not embedded in a command or shell history.

~~~fish
mkdir -p ~/restore-work
cp ~/storage/shared/Termux-Backup/PHONE_private_TIMESTAMP/private-config.tar.gz.enc ~/restore-work/
cd ~/restore-work
openssl enc -d -aes-256-cbc -pbkdf2 -in private-config.tar.gz.enc -out private-config.tar.gz
tar -tzf private-config.tar.gz
~~~

Replace the source path with the actual archive path. The command prompts for the encryption passphrase. The tar listing lets you inspect the contents before extracting anything.

Extract to a separate staging directory first:

~~~fish
mkdir -p ~/restore-work/extracted
tar -xzf private-config.tar.gz -C ~/restore-work/extracted
~~~

Review the staged files, then copy back only the settings you actually intend to restore. Do not bulk-extract over HOME.

Remove the temporary plaintext staging files after successful restoration:

~~~fish
rm -rf ~/restore-work
~~~

Flash storage and filesystem behaviour mean deletion tools cannot guarantee physical erasure. The main protection is to keep plaintext in Termux private app storage and avoid copying it into shared storage.

## 10. Troubleshooting

### backup: command not found

Check that config.fish defines the function, then reload it:

~~~fish
source ~/.config/fish/config.fish
type -a backup
~~~

### Script not found

~~~fish
ls -l ~/scripts/backup-termux.sh
~~~

If missing, repeat the installation copy step and verify the downloaded filename.

### Shared storage path missing

~~~fish
termux-setup-storage
ls -la ~/storage
~~~

Grant the Android permission prompt.

### OpenSSL unavailable

~~~fish
command -v openssl
pkg install openssl
~~~

Install the package if it is missing. Do not change the encryption algorithm in an existing backup workflow without reviewing compatibility and security implications.

### Wrong device label

~~~fish
echo $DEVICE_LABEL
set -gx DEVICE_LABEL PHONE
~~~

Use TABLET on the tablet. The label affects naming only.

## 11. Security rules

- Never include private SSH keys in either backup mode.
- Review portable archive metadata and config before sharing.
- Keep encrypted private archives private.
- Store the encryption passphrase separately.
- Never publish .env files, passwords, tokens, recovery codes or student data.
- Treat secret scanning as a warning mechanism, not proof of safety.
- Restore selected files rather than overwriting another device's complete HOME directory.
