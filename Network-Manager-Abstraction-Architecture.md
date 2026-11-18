# Network Manager Abstraction Architecture (`arch_omarchy_network_manager_v35.rs`)

## Overview
SigmaOS abstracts IWD (`iwctl`) and NetworkManager (`nmcli`) into a unified connection state machine and DNS resolver management engine, inspired by Arch Linux's minimal IWD defaults and Omarchy's streamlined connectivity configuration.

## Key Capabilities
- **Connection State Machine**: Seamless tracking across `Disconnected`, `Scanning`, `Connecting`, `Connected`, and `NeedAuth`.
- **Dual Backend Management**: Supports `Iwd`, `NetworkManager`, or unified hybrid mode.
- **DNS Resolver Dispatch**: Automatic symlink management for `systemd-resolved`, `unbound`, `dnsmasq`, and static configurations.
- **Wi-Fi & Wired Profile Generation**: Generates native `/var/lib/iwd/<ssid>.psk` configuration files or `nmcli connection add` commands.

## Architecture
```mermaid
flowchart TD
    A[SigmaOS Network Manager] --> B[IWD Backend Engine]
    A --> C[NetworkManager Backend]
    A --> D[DNS Resolver Dispatch]
    B --> E[/var/lib/iwd Profile]
    B --> F[iwctl Station Commands]
    C --> G[nmcli Profiles]
    D --> H[/etc/resolv.conf Symlink]
```

## Verification
- Unit tested under `rustc --edition 2021 --test` with 5 AAA tests passing.
- Commited in `bf13b33bb5`.
