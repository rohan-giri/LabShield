## LabShield v0.1.0-alpha

A small WireGuard VPN kill switch for Kali/Debian lab VMs, built on `nft` and `wg-quick`. I wrote the original scripts for my own Kali lab and packaged them into a configurable tool for other students.

**What's in it**
- `lab-firewall`: nftables kill switch. All outbound traffic is dropped except loopback, the VPN interface and the VPN endpoint (IPv4 and IPv6).
- `lab on|off|status`: starts the kill switch, then the VPN. If the VPN fails, the kill switch stays on.
- `lab-killswitch.service`: loads the kill switch at boot.
- `/etc/labshield.conf`: configurable VPN interface, endpoint, optional LAN and admin-SSH exceptions.

**Security**
- Fails closed: a missing or invalid config blocks external traffic instead of leaving it open. Recovery steps, including a kernel-parameter fallback, are in the README.
- Config must be root-owned and not group/world-writable; values are validated; rules are replaced atomically.
- `off` and `status` work without a valid config.

**Tested on** Kali Linux Rolling in VirtualBox (NAT) with ProtonVPN over WireGuard: VPN connect, DNS leak capture, kill switch blocking IPv4/IPv6/DNS, tunnel failure, SSH access, invalid configs, reboot protection and recovery.

**Known limitations:** IPv4 endpoint only, outbound filtering only, no DHCP exception, no auto-reconnect, one tested environment.

**This is alpha software that changes firewall rules as root. Try it in a disposable VM first.**
