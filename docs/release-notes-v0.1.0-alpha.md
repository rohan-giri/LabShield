## LabShield v0.1.0-alpha

First public alpha: a small WireGuard VPN kill switch for Kali/Debian lab VMs, using only `nft` and `wg-quick`.

**What's in it**
- `lab-firewall`: nftables kill switch. All outbound traffic is dropped except loopback, the VPN interface, and the VPN endpoint (IPv4 and IPv6).
- `lab on|off|status`: starts the kill switch, then the VPN. If the VPN fails, the kill switch stays on.
- `lab-killswitch.service`: loads the kill switch at boot.
- `/etc/labshield.conf`: configurable VPN interface, endpoint, optional LAN exceptions and admin-SSH exception.

**Security hardening**
- Config must be root-owned and not group/world-writable. The path is fixed, inherited environment values are ignored, and values are validated before reaching nft.
- Atomic rule replacement: no unprotected gap, and bad rules never remove an existing kill switch.
- `off` and `status` work without a valid config, so recovery is always possible.

**Tested on:** Kali Linux Rolling in VirtualBox (NAT), ProtonVPN over WireGuard: VPN connect, kill switch blocking IPv4/IPv6/DNS, tunnel drop, `lab off`, reboot persistence, and config validation.

**Known limitations:** IPv4 endpoint only, outbound filtering only, no DHCP exception, no auto-reconnect, one tested environment, and if the config is missing or invalid at boot the kill switch is not loaded.

**This is alpha software that changes firewall rules as root. Try it in a disposable VM first.** See the README for install, usage and recovery.
