# Changelog

## [0.1.0-alpha] - Unreleased
First alpha. Based on a working personal Kali lab setup, made configurable.

### Added
- `lab-firewall`: nftables outbound kill switch (loopback, VPN interface, and VPN endpoint allowed; everything else dropped, IPv4 and IPv6).
- `lab on|off|status`: WireGuard (`wg-quick`) wrapper that keeps the kill switch on if the VPN fails.
- `lab-killswitch.service`: loads the kill switch at boot.
- `/etc/labshield.conf`: interface, endpoint, optional `LAN_ALLOW` and `ADMIN_SSH_GW`.

### Security
- Config must be root-owned and not group/world-writable; its path is fixed; inherited environment values are ignored.
- Config values are validated before they reach nft rules.
- `lab-firewall on` replaces the table atomically: no unprotected gap, and the existing table is kept if the new rules are rejected.
- `off` and `status` work without a valid config, for recovery.
