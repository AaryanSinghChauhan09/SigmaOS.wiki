# Arch & Omarchy Live OS Installer & Bootstrap Subsystem

## Overview
SigmaOS incorporates a modular live installer and bootstrap planning engine (`arch_omarchy_live_installer.rs`), drawing inspiration from `archinstall`, Omarchy's setup wizard, and Debian's partition preseed conventions.

## Core Capabilities

### 1. Partition & Filesystem Planning
- **Btrfs Subvolume Layout**: Automates partitioning and layout for modern subvolumes:
  - `@` (Root system)
  - `@home` (User data)
  - `@snapshots` (Snapper / Timeshift rollback points)
  - `@var_log` (Journal and audit storage)
- **Ext4, XFS, and ZFS Support**: Fully configured format sequences for server and workstation roles.

### 2. Desktop Persona Provisioning
| Persona | Packages Selected | Compositor/Shell |
|---------|------------------|------------------|
| `omarchy-hyprland` | `hyprland`, `waybar`, `wofi`, `kitty`, `wallust`, `pipewire` | Hyprland dynamic tiling with Wallust theme |
| `arch-minimal-cli` | `neovim`, `tmux`, `htop`, `networkmanager` | Minimal headless/power-user CLI |
| `sigma-zenith` | `zenith-compositor`, `zenith-shell` | Sovereign Zenith native desktop |

### 3. Bootstrap Orchestration
- Generates reproducible `pacstrap /mnt <packages>` sequences.
- Automates UUID-based fstab generation (`genfstab -U /mnt >> /mnt/etc/fstab`).

## Verification
- **Unit Tests**: 5 passing AAA tests under Rust 2021.
- **Safety**: `#![forbid(unsafe_code)]`.
