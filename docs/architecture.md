# System architecture

## Device roles

| Device | Operating system | Role |
|---|---|---|
| Windows PC | Windows 11 | Desktop development, SSH client/server, access Termux files |
| PHONE | Android + Termux | Primary mobile development environment |
| TABLET | Android + Termux | Secondary mobile development environment |

All three devices are intended to communicate over trusted local Wi-Fi. Each device can act as both SSH client and SSH server. The destination server must be running before a client can connect.

## Connection model

~~~text
                 Trusted local Wi-Fi
                         |
          +--------------+--------------+
          |              |              |
      Windows PC       PHONE          TABLET
      SSH :22       Termux :8022   Termux :8022
          |              |              |
          +--------------+--------------+
~~~

These are intended/default ports discussed for this setup. Confirm actual listeners and firewall rules before connecting.

## Example connection directions

- Windows connects to PHONE.
- PHONE connects to Windows.
- PHONE connects to TABLET.
- TABLET connects to PHONE.
- Windows and TABLET connect in either direction when endpoints are reachable and authorized.

## Address management

Prefer DHCP reservations in the Wi-Fi router. This provides predictable LAN addresses without manually assigning static IP settings inside Android.

Example addresses below are documentation placeholders only:

~~~text
PC      192.168.1.100
PHONE   192.168.1.101
TABLET  192.168.1.102
~~~

Do not copy these examples into a live configuration unless they match the actual network.

## Network prerequisites

- Devices must be on a network that permits client-to-client traffic.
- Router AP/client isolation must not block required connections.
- Windows Firewall must permit inbound SSH on the intended trusted network profile.
- Android battery management may stop background Termux processes.
- Do not expose Termux SSH through public router port forwarding.

## Trust model

Generate a distinct Ed25519 key pair on each originating device. Keep its private key on that device. Install only the public key in the destination account's authorized_keys file. Verify host fingerprints before accepting them.
