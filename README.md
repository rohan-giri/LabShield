# LabShield

[![CI](https://github.com/rohan-giri/LabShield/actions/workflows/ci.yml/badge.svg)](https://github.com/rohan-giri/LabShield/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Status: alpha](https://img.shields.io/badge/status-alpha-orange)

A small WireGuard VPN kill switch for Kali/Debian lab VMs. Two Bash scripts and a systemd unit, built on `nft` and `wg-quick`. If the VPN isn't up, your lab traffic doesn't leave.

> **Alpha (v0.1.0-alpha).** I've tested it on one setup (see [Tested](#tested)), so please try it in a cloned VM first. With no VPN running, the kill switch blocks all internet access on purpose.

## Why I built LabShield
I use Kali every day in my personal cybersecurity lab, and I wanted a guarantee that nothing I run there can leave my machine outside my VPN, even by accident. A dropped tunnel or a forgotten `lab on` shouldn't mean a scan or a lookup goes out from my real IP.

So I wrote a couple of small scripts: a firewall rule set that drops everything except the VPN, and a wrapper to bring the VPN up behind it. They've been doing that job on my own Kali VM, and I figured other students setting up a lab might want the same thing, so I turned them into something configurable that anyone can drop in.

### Original scripts vs this alpha
- **My original scripts** are what I run daily on my Kali VM with Proton VPN. They have my interface name and VPN endpoint hardcoded, so they only work for me.
- **LabShield v0.1.0-alpha** is the same idea cleaned up for sharing: the interface, endpoint and optional exceptions are read from `/etc/labshield.conf`, the config is validated, and it fails closed. This is new code around the old logic. I tested it in a cloned VM, but it is not yet what runs on my main VM.

## What it does
- `lab-firewall` loads an nftables table that drops all outbound traffic except loopback, the VPN interface, and the VPN endpoint. The table is `inet`, so IPv4 and IPv6 are both covered.
- `lab on|off|status` enables the kill switch, then brings the WireGuard VPN up. If the VPN fails to start, the kill switch stays on.
- `lab-killswitch.service` loads the kill switch at boot, before the network comes up.
- If the config is missing or invalid, `lab-firewall on` blocks external traffic instead of leaving it open (see [Fail-closed behaviour](#fail-closed-behaviour)).

## Requirements
Debian/Kali with `nftables`, `wireguard-tools` (`wg`, `wg-quick`), `resolvconf` or `openresolv` (so the VPN's DNS gets applied), `sudo`, and a WireGuard config from your VPN provider.

## Install
As root, ideally in a test VM:
```
install -m 755 lab /usr/local/bin/lab
install -m 700 lab-firewall /usr/local/sbin/lab-firewall
install -m 644 labshield.conf.example /etc/labshield.conf   # then edit it
install -m 644 lab-killswitch.service /etc/systemd/system/
```
Put your own WireGuard config in `/etc/wireguard/<VPN_IFACE>.conf` (mode 600). It never goes in this repo.

To load the kill switch at every boot: `systemctl enable lab-killswitch.service`. Edit the config **before** enabling it (see below for what happens otherwise).

## Configure `/etc/labshield.conf`
| Variable | Meaning |
|---|---|
| `VPN_IFACE` | WireGuard interface name (matches `/etc/wireguard/<name>.conf`) |
| `ENDPOINT_IP` / `ENDPOINT_PORT` | VPN server IPv4 and UDP port (the `Endpoint =` in your WireGuard config) |
| `LAN_ALLOW` | optional CIDRs allowed outbound, e.g. a lab subnet. Anything listed here bypasses the VPN. |
| `ADMIN_SSH_GW` | optional: allow replies from local SSH to this address (e.g. `10.0.2.2` on VirtualBox NAT) so you keep SSH access |

If your VPN server changes, update `ENDPOINT_IP`/`ENDPOINT_PORT` and run `sudo lab-firewall on` again.

## Use
```
lab on       # kill switch + VPN
lab status   # kill switch state, VPN state, and your egress IP
lab off      # VPN down, kill switch off
```
`lab` uses `sudo` for `wg-quick`, `wg` and `lab-firewall`.

## Fail-closed behaviour
If `/etc/labshield.conf` is missing, invalid, or not safe (see below), `lab-firewall on` installs a loopback-only rule set and exits with an error. At boot that means the VM comes up with **no external network access**, rather than with an unprotected one. If a working kill switch is already loaded, a bad config leaves it as it was.

Because that block also stops SSH to the VM, you'll need the VM console to fix it.

## Recovery
These work even if the config is missing or broken (run them from the console if you're blocked):
```
sudo lab-firewall off                          # remove the kill switch
sudo nft delete table inet lab_killswitch      # same thing without the script
sudo systemctl disable lab-killswitch.service  # stop it loading at boot
```
If you can't log in at all, boot once with `systemd.mask=lab-killswitch.service` added to the kernel command line (press `e` at the GRUB menu, add it to the `linux` line, then Ctrl-X). That boots without the kill switch so you can fix `/etc/labshield.conf`, then run `sudo lab-firewall on`.

## Security notes
- `/etc/labshield.conf` is sourced as a shell file by root. Both scripts refuse to run unless it is owned by root and not group/world-writable. The path is fixed (no environment override) and inherited environment values are ignored.
- Values are validated before they reach nft rules. `lab-firewall on` replaces the table in one atomic nft transaction, so rejected rules never remove a working kill switch.
- `off` and `status` don't read the config.
- Anything in `LAN_ALLOW`, and the `ADMIN_SSH_GW` exception, deliberately bypasses the VPN. Keep them as small as you can.
- This is outbound filtering only, so don't treat it as a full host firewall.
- Never commit VPN configs, keys or real endpoints. `.gitignore` blocks common ones, but check `git diff --cached` before pushing.

See [SECURITY.md](SECURITY.md) to report a vulnerability.

## Tested
Kali Linux Rolling (kernel 7.1) in VirtualBox with NAT networking, ProtonVPN over WireGuard:
- **VPN:** `lab on` connects, the egress IP changes, and a repeated `lab on` is harmless.
- **DNS:** the only resolver is the tunnel's, and a packet capture on the physical NIC showed nothing except traffic to the VPN endpoint.
- **Kill switch:** with no VPN, IPv4, IPv6 and DNS are blocked, and SSH to the VM keeps working with `ADMIN_SSH_GW`.
- **Tunnel failure:** after `wg-quick down`, traffic stays blocked.
- **Reboot:** the kill switch is active at boot, and `lab on` works from a cold boot.
- **Bad config:** a rejected value, an unsafe config and an empty config all fail closed (a boot with an invalid config left the VM unreachable). The kernel-parameter recovery above worked.

Not tested: other VPN providers, bridged or host-only networking, other distributions, long-running reconnects, IPv6 endpoints.

## Known limitations
- IPv4 endpoint only.
- Outbound filtering only; no input rules.
- No DHCP exception, so lease renewals are blocked while the kill switch is on.
- DNS relies on the `DNS =` line in your WireGuard config being applied by `wg-quick`.
- `lab status` queries `api.ipify.org` through the tunnel to show your IP.
- No automatic reconnect.
- Tested on one environment so far.

## License
MIT. See [LICENSE](LICENSE).
