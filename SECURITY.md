# Security Policy

LabShield is alpha software that runs as root and changes firewall rules. Please treat it accordingly and test in a disposable VM.

## Reporting a vulnerability
Please do **not** open a public issue for security problems. Use GitHub's private reporting: **Security → Report a vulnerability** on this repository. Include the version, your environment, and steps to reproduce.

This is a personal project, so response times are best effort.

## Scope
In scope: privilege issues (config parsing, file permissions, injection into nft rules), and cases where the kill switch fails open (traffic leaving outside the VPN).

Out of scope: the VPN provider or WireGuard itself, and anything that needs root on the machine already.

## Supported versions
Only the latest release.

## Safe use
- Never commit or share your WireGuard config, private keys or real endpoints.
- `/etc/labshield.conf` must be root-owned and not group/world-writable. It is executed as shell code by root.
