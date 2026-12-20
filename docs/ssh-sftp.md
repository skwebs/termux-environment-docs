# SSH and SFTP on Termux

## Installed components

The PHONE package inventory includes openssh and openssh-sftp-server. The recorded OpenSSH package version is 10.3p1. Termux commonly uses TCP port 8022, but verify the actual port on each device.

## Check the SSH server process

~~~fish
pgrep -a sshd
~~~

A main server process and sshd-session processes can coexist. Session processes do not automatically indicate duplicate listening servers.

## Start and stop

Start:

~~~fish
sshd
~~~

Stop:

~~~fish
pkill sshd
~~~

Stopping the server disconnects active sessions and can break an SSHFS mount.

## Test the local TCP listener

If Netcat is installed:

~~~fish
nc -zv 127.0.0.1 8022
~~~

This checks whether a TCP service accepts connections on local port 8022. It does not authenticate a user or validate a key.

Some Android environments restrict socket/netlink inspection. A permission warning from ss does not by itself prove SSH is unavailable.

## Connect to Termux

SSH template:

~~~bash
ssh -p 8022 TERMUX_USERNAME@PHONE_LAN_IP
~~~

SFTP template:

~~~bash
sftp -P 8022 TERMUX_USERNAME@PHONE_LAN_IP
~~~

Replace placeholders with the destination device's actual username and LAN address. Find the Termux username on the destination:

~~~fish
whoami
~~~

Do not assume PHONE and TABLET use the same Termux username.

## Generate an Ed25519 client key

Run on the device that initiates SSH connections:

~~~fish
ssh-keygen -t ed25519
~~~

To specify a distinct filename:

~~~fish
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_this_device
~~~

These commands create a private key and matching public key. Use a passphrase where appropriate.

## Key distribution model

- The private key stays on the originating device.
- Copy only the matching public key to the destination.
- Append the public key to the destination account's ~/.ssh/authorized_keys.
- Never copy a private key to another device as a shortcut.
- Keep authorized_keys private because it identifies trusted client keys.

## SSH directory permissions

Typical restrictive permissions on Termux:

~~~fish
chmod 700 ~/.ssh
chmod 600 ~/.ssh/config
chmod 600 ~/.ssh/authorized_keys
~~~

Run only for paths that exist and belong to the current account. Private key files should also be restricted, typically mode 600.

Do not disable password authentication until key login has been tested from every required client and a recovery route exists.

## Host-key verification

On first connection, verify the server fingerprint through a trusted channel before accepting it. Treat an unexpected host-key change as a security event; do not bypass the warning without investigation.
