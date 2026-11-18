# Wayland Environment Variables & Toolchain Profile Subsystem

## Overview
SigmaOS incorporates a unified environment export engine (`arch_omarchy_session_env_v35.rs`). Inspired by Omarchy's comprehensive `hyprland.conf` environment configuration and Arch Linux's `/etc/profile.d/` standard toolchain exports, this subsystem ensures that GTK, Qt, SDL, and graphics pipelines route cleanly into native Wayland protocols.

## Core Environment Profiles

### 1. Toolkit Wayland Enforcement
- **GTK**: `GDK_BACKEND=wayland,x11,*`
- **Qt**: `QT_QPA_PLATFORM=wayland;xcb`, `QT_QPA_PLATFORMTHEME=qt5ct`, `QT_AUTO_SCREEN_SCALE_FACTOR=1`
- **SDL & Clutter**: `SDL_VIDEODRIVER=wayland`, `CLUTTER_BACKEND=wayland`

### 2. Desktop Identity & XDG Portal Routing
- `XDG_CURRENT_DESKTOP=Hyprland`
- `XDG_SESSION_TYPE=wayland`
- `XDG_SESSION_DESKTOP=Hyprland`

### 3. Default Application Handlers
- `EDITOR=nvim`
- `TERMINAL=kitty`
- `BROWSER=firefox`

## Dual Serialization
Exports to both:
- Shell init script: `/etc/profile.d/sigmaos-wayland.sh`
- Hyprland directive block: `env = <KEY>,<VALUE>`

## Verification
- **Unit Testing**: 4 AAA unit tests passing under Rust 2021.
- **Safety**: Safe code without external C runtime dependencies.
