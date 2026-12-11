# LabShield

[![CI](https://github.com/rohan-giri/LabShield/actions/workflows/ci.yml/badge.svg)](https://github.com/rohan-giri/LabShield/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Status: alpha](https://img.shields.io/badge/status-alpha-orange)

A small WireGuard VPN kill switch for Kali/Debian lab VMs, for students who want their lab traffic to leave only through the VPN. Two Bash scripts and one systemd unit, using only `nft` and `wg-quick`.

> **Alpha (v0.1.0-alpha).** It has been functionally tested on one setup only (see [Tested](#tested)). Try it in a cloned VM first. A kill switch with no VPN up blocks all internet access by design.

## What it does
- `lab-firewall` loads an nftables table that drops all outbound traffic except loopback, the VPN interface, and the VPN endpoint. It covers IPv4 and IPv6, since the table is `inet`.
- `lab on|off|status` enables the kill switch, then brings the WireGuard VPN up. If the VPN fails to start, the kill switch stays on.
- `lab-killswitch.service` loads the kill switch at boot, before the network comes up.

## Requirements
Debian/Kali with `nftables` (`nft`), `wireguard-tools` (`wg`, `wg-quick`), `resolvconf` or `openresolv` (so the VPN's DNS is applied), `sudo`, and a WireGuard config from your VPN provider.

## Install (as root, in a test VM)
```
install -m 755 lab /usr/local/bin/lab
install -m 700 lab-firewall /usr/local/sbin/lab-firewall
install -m 644 labshield.conf.example /etc/labshield.conf   # then edit it
install -m 644 lab-killswitch.service /etc/systemd/system/
```
Put your own WireGuard config in `/etc/wireguard/<VPN_IFACE>.conf` (mode 600). It is never part of this repo.

To load the kill switch at every boot: `systemctl enable lab-killswitch.service`.

## Configure `/etc/labshield.conf`
| Variable | Meaning |
|---|---|
| `VPN_IFACE` | WireGuard interface name (matches `/etc/wireguard/<name>.conf`) |
| `ENDPOINT_IP` / `ENDPOINT_PORT` | VPN server IPv4 and UDP port (the `Endpoint =` in your WireGuard config) |
| `LAN_ALLOW` | optional CIDRs allowed outbound (e.g. a lab subnet). Anything you list here bypasses the VPN. |
| `ADMIN_SSH_GW` | optional: allow replies from local SSH to this address (e.g. `10.0.2.2` on VirtualBox NAT), so you keep SSH access |

If your VPN server changes, update `ENDPOINT_IP`/`ENDPOINT_PORT` and run `sudo lab-firewall on` again.

## Use
```
lab on       # kill switch + VPN
lab status   # kill switch state, VPN state, and your egress IP
lab off      # VPN down, kill switch off
```
`lab` uses `sudo` for `wg-quick`, `wg` and `lab-firewall`.

## Recovery (locked out of the network)
These work even if `/etc/labshield.conf` is missing or broken:
```
sudo lab-firewall off                          # remove the kill switch
sudo nft delete table inet lab_killswitch      # same thing, without the script
sudo systemctl disable lab-killswitch.service  # stop it loading at boot
```
If the kill switch is stuck at boot and you can't log in over the network, use the VM console. As a last resort, boot with `systemd.mask=lab-killswitch.service` on the kernel command line.

## Security notes
- `/etc/labshield.conf` is sourced as a shell file. Both scripts refuse to run unless it is owned by root and not group/world-writable. The path is fixed (no environment override), and inherited environment values are ignored.
- Values are validated before use. `lab-firewall on` replaces the table in a single atomic nft transaction, so bad rules are rejected and an existing kill switch stays in place.
- `off` and `status` do not read the config.
- **If the config is missing or invalid at boot, the kill switch is not loaded** (`lab-killswitch.service` fails, visible in `systemctl status`). Check `lab status` after changing the config.
- Never commit VPN configs, keys or real endpoints. `.gitignore` blocks common ones, but check `git diff --cached` before pushing.

See [SECURITY.md](SECURITY.md) to report a vulnerability.

## Tested
Kali Linux Rolling (kernel 7.1) in VirtualBox with NAT networking, ProtonVPN over WireGuard:
- `lab on`: the VPN connects, the egress IP changes, DNS goes only to the tunnel's resolver, and a packet capture on the physical NIC showed only endpoint traffic.
- Kill switch with no VPN: IPv4, IPv6 and DNS are blocked, and SSH to the VM keeps working (with `ADMIN_SSH_GW`).
- VPN drops (`wg-quick down`): traffic stays blocked.
- `lab off`: normal networking returns. Repeating `lab on` is safe.
- Reboot: the kill switch is active at boot, and `lab on` works from a cold boot.
- Config handling: bad or injected values are rejected, a rejected rule set leaves the existing kill switch in place, and a non-root or group/world-writable config is refused.

Not tested: other VPN providers, bridged or host-only networking, other distributions, long-running reconnects, IPv6 endpoints.

## Known limitations
- IPv4 endpoint only.
- Outbound filtering only. There are no input rules.
- No DHCP exception, so lease renewals are blocked while the kill switch is on.
- DNS depends on the `DNS =` line in your WireGuard config being applied by `wg-quick`.
- `lab status` queries `api.ipify.org` through the tunnel to show your IP.
- No automatic reconnect.

## License
MIT. See [LICENSE](LICENSE).
