# 28 — Network Development and Maintenance Plan

## Stack
SigmaOS uses a layered network stack: Kernel -> netfilter/nftables -> NetworkManager -> Waybar widget.

## Components
| Layer | Implementation | Status |
|-------|---------------|--------|
| L2 | Linux MAC bridge | Active |
| L3 | IPv4/IPv6 dual-stack | Active |
| DNS | systemd-resolved + DoH | Active |
| Firewall | nftables ruleset | Active |
| VPN | WireGuard kernel module | Active |
| Monitoring | vnstat + netdata | Planned |

## Maintenance Schedule
- Nftables rules: reviewed every rolling release.
- WireGuard keys: rotated every 90 days.
- DNS fallback: Quad9 (9.9.9.9) + Cloudflare (1.1.1.1).
