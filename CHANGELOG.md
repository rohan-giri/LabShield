# Changelog

## [0.1.0-alpha] - 2026-12-11
First alpha. Based on my working Kali lab scripts, made configurable.

### Added
- `lab-firewall`: nftables outbound kill switch (loopback, VPN interface and VPN endpoint allowed; everything else dropped; IPv4 and IPv6).
- `lab on|off|status`: WireGuard (`wg-quick`) wrapper that keeps the kill switch on if the VPN fails.
- `lab-killswitch.service`: loads the kill switch at boot.
- `/etc/labshield.conf`: interface, endpoint, optional `LAN_ALLOW` and `ADMIN_SSH_GW`.

### Security
- Fail closed: a missing or invalid config installs a loopback-only rule set (an already-working kill switch is left in place).
- Config must be root-owned and not group/world-writable; its path is fixed; inherited environment values are ignored.
- Config values are validated before they reach nft rules.
- `lab-firewall on` replaces the table atomically: no unprotected gap.
- `off` and `status` work without a valid config, for recovery.
- Documented recovery, including a kernel-parameter fallback.
