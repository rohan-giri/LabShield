# LabShield v0.1 (alpha)

A tiny WireGuard VPN kill switch for Kali/Debian lab VMs. Two Bash scripts and one systemd unit, using only `nft` and `wg-quick`.

**Status: alpha. Functionally tested only on one setup (Kali Rolling in VirtualBox, NAT networking, Proton VPN over WireGuard). Test in a cloned VM first.**

## Tested (Kali Rolling, VirtualBox NAT, ProtonVPN WireGuard)
- `lab on`: VPN connects, egress IP changes, DNS goes only to the tunnel's resolver; a packet capture on the physical NIC showed only endpoint traffic.
- Kill switch with no VPN: IPv4, IPv6 and DNS are blocked; SSH to the VM keeps working (with `ADMIN_SSH_GW`).
- VPN drops (`wg-quick down`): traffic stays blocked.
- `lab off`: normal networking returns. Repeated `lab on` is safe.
- Reboot: the kill switch is active at boot; `lab on` works from a cold boot.
- Config handling: bad or injected values are rejected; a rejected rule set leaves the existing kill switch in place; a group/world-writable or non-root config is refused.

Not tested: other VPN providers, bridged/host-only networking, non-Kali distros, long-running reconnects, IPv6 endpoints.

## What it does
- `lab-firewall` loads an nftables table that drops all outbound traffic except loopback, the VPN interface, and the VPN endpoint (IPv4 and IPv6 are both covered, since the table is `inet`).
- `lab on|off|status` enables the kill switch, then brings the VPN up. If the VPN fails, the kill switch stays on.
- `lab-killswitch.service` loads the kill switch at boot, before the network comes up.

## Install (as root, in a test VM)
```
install -m 755 lab /usr/local/bin/lab
install -m 700 lab-firewall /usr/local/sbin/lab-firewall
install -m 644 labshield.conf.example /etc/labshield.conf   # then edit it
install -m 644 lab-killswitch.service /etc/systemd/system/
```
Put your own WireGuard config in `/etc/wireguard/<VPN_IFACE>.conf` (mode 600). It is never part of this repo.

Optionally: `systemctl enable lab-killswitch.service` to enable the kill switch at boot.

## Configure `/etc/labshield.conf`
| Variable | Meaning |
|---|---|
| `VPN_IFACE` | WireGuard interface name (matches `/etc/wireguard/<name>.conf`) |
| `ENDPOINT_IP` / `ENDPOINT_PORT` | VPN server IPv4 and UDP port |
| `LAN_ALLOW` | optional CIDRs allowed outbound (e.g. a lab subnet) |
| `ADMIN_SSH_GW` | optional: allow replies to local SSH (e.g. `10.0.2.2` on VirtualBox NAT) |

If the VPN server changes, update `ENDPOINT_IP`/`ENDPOINT_PORT` and re-run `sudo lab-firewall on`.

## Use
```
lab on       # kill switch + VPN
lab status
lab off      # VPN down, kill switch off
```
`lab` needs `sudo` rights for `wg-quick`, `wg` and `lab-firewall`.

## Security notes
- `/etc/labshield.conf` is sourced as a shell file, so both scripts refuse to run unless it is owned by root and not group/world-writable. The path is fixed (no environment override).
- Values are validated before use. `lab-firewall on` replaces the table in a single atomic nft transaction: bad rules are rejected and the existing kill switch stays in place.
- `ADMIN_SSH_GW` allows replies from local port 22 to that one address, so SSH to the VM keeps working. SSH sessions survive turning the kill switch on.
- A kill switch with no VPN up blocks all internet access by design. `lab off` removes it.

## Known limits
- IPv4 endpoint only. Outbound filtering only (no input rules). No DHCP exception: unrelated renewals are blocked while the kill switch is on.
- DNS relies on the `DNS =` line in your WireGuard config being applied by `wg-quick` (needs `resolvconf`/`openresolv`).
- `lab status` queries `api.ipify.org` through the tunnel to show your IP.

## Security
Never commit VPN configs, keys, or real endpoints. `.gitignore` blocks common ones, but check with `git diff --cached` before pushing.

## License
MIT
