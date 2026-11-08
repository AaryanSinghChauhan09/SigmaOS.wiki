# SigmaOS firewall component boundaries

The firewall repositories serve distinct API layers and should share a clear
policy boundary instead of duplicating generic rule types:

- [`SigmaOS-firewall`](https://github.com/AaryanSinghChauhan09/SigmaOS-firewall)
  owns shared rule, chain, NAT, and connection-tracking data models. Its Rust
  crate does not apply rules to the host.
- [`SigmaOS-firewalld`](https://github.com/AaryanSinghChauhan09/SigmaOS-firewalld)
  models zones, services, and rich rules for a zone-oriented policy API.
- [`SigmaOS-ufw`](https://github.com/AaryanSinghChauhan09/SigmaOS-ufw) models a
  simplified allow/deny policy interface.
- [`SigmaOS-nftables`](https://github.com/AaryanSinghChauhan09/SigmaOS-nftables)
  models nftables tables, chains, expressions, and verdicts for a lower-level
  backend integration.

The shared crate now exports its existing typed modules and removes an unused,
overlapping port-only rule model. Runtime enforcement, privilege checks, and
kernel interaction remain backend responsibilities. Review dependency and API
compatibility before any future repository archival or source migration.
