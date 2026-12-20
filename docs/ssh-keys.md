# SSH keys, host verification and access control

SSH keys let one device authenticate to another without repeatedly sharing an account password. Use one key pair per originating device.

## 1. Understand the key files

- Private key: id_ed25519 — secret; never share or upload.
- Public key: id_ed25519.pub — installed on destination devices to grant access.
- authorized_keys — public keys trusted by a destination account.
- known_hosts — host fingerprints previously accepted by a client.

A public key is not enough to log in without its matching private key, but it still identifies a device. Do not publish it casually.

## 2. Generate a key on each client

Run on the client device, not on the server:

~~~fish
mkdir -p ~/.ssh
chmod 700 ~/.ssh
ssh-keygen -t ed25519 -a 64 -f ~/.ssh/id_ed25519
~~~

Choose a strong passphrase when prompted. If the file already exists, do not overwrite it; choose another filename or securely back up the existing key.

Use distinct filenames if a device manages multiple identities, such as id_ed25519_phone or id_ed25519_tablet. Windows OpenSSH can generate a key in PowerShell with ssh-keygen -t ed25519.

## 3. Install only the public key on the destination

If ssh-copy-id is available on the client:

~~~bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub -p 8022 TERMUX_USERNAME@PHONE_LAN_IP
~~~

If it is unavailable, display the public key:

~~~fish
cat ~/.ssh/id_ed25519.pub
~~~

Copy the complete single-line public key through a trusted channel. On the destination, append it to authorized_keys. Do not overwrite existing entries:

~~~fish
mkdir -p ~/.ssh
chmod 700 ~/.ssh
micro ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
~~~

Paste the key as one line on a new line. Preserve existing entries.

## 4. Verify login before changing password authentication

From the client:

~~~bash
ssh -p 8022 TERMUX_USERNAME@PHONE_LAN_IP
~~~

Confirm login uses the intended key. Test every client-to-server direction required. Keep a recovery method until all connections are verified.

Do not disable password authentication merely because one client works.

## 5. Verify the host fingerprint

On first connection, SSH may ask whether to trust the host. Verify the fingerprint on the destination through a separate trusted channel before accepting it. An unexpected host-key change can mean the server was reinstalled, host keys regenerated, or the connection is being intercepted. Investigate before removing an old known_hosts entry.

## 6. Restrict file permissions

Typical Termux permissions:

~~~fish
chmod 700 ~/.ssh
chmod 600 ~/.ssh/config
chmod 600 ~/.ssh/authorized_keys
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
~~~

Run only for files that exist and belong to the current user. Private keys must not be copied to shared storage or another device.

## 7. Maintain the device trust relationship privately

Keep a private record of which client's public key is installed on which server. Do not publish the matrix or key material. When a device is retired, remove its public key from each destination's authorized_keys file.
