# Three-device network design

| Device | Intended SSH port |
|---|---:|
| Windows PC | 22 |
| Android PHONE / Termux | 8022 |
| Android TABLET / Termux | 8022 |

These are intended ports, not proof that a server is listening. Prefer router DHCP reservations for stable addresses. Keep real IPs, MAC addresses, SSIDs and router credentials out of public documentation.

## Troubleshooting reachability

1. Confirm both devices are on the intended network.
2. Confirm the destination SSH server is running.
3. Confirm the destination port.
4. Check AP/client isolation and guest-network restrictions.
5. Check Windows Firewall if Windows is the destination.
6. Test TCP reachability before debugging SSH authentication.

Allow inbound Windows SSH only on the trusted Private network profile where possible. Do not expose Termux SSH with router port forwarding.
