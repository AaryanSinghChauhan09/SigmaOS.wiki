# Omarchy Hyprland & Wayland Desktop Engine

## Overview
The `SigmaOS-omarchy` component provides an aesthetic, hardware-accelerated Wayland desktop session built upon modern Hyprland tiling compositor primitives, Waybar panel integration, and Wallust theme color switching.

## Architecture & Subsystem Features

### 1. Hyprland Configuration Generator (`hyprland.rs`)
Programmatically models and outputs strict `hyprland.conf` directives:
- **Layout Management**: Configurable `dwindle` and `master` tiling layouts with pixel-perfect `gaps_in`, `gaps_out`, and borders.
- **Dynamic Workspaces**: Strict multi-monitor assignment via `workspace = <id>, monitor:<name>, default:true`.
- **Window Rules Engine (`windowrulev2`)**:
  - Automatically floats utility dialogues and mixers (`pavucontrol`, `nm-connection-editor`).
  - Controls window opacity and transparency styling (e.g. `0.90` on Kitty / terminal emulators).

### 2. System Diagnostic Doctor
Inspects runtime system facts and classifies health states (`Pass`, `Warn`, `Fail`):
- Checks Wayland display server and Hyprland instance signatures (`HYPRLAND_INSTANCE_SIGNATURE`).
- Inspects Waybar status, active Wallust theme, PipeWire/PulseAudio servers, and pending rolling updates.

### 3. First-Boot Setup Wizard
State machine guiding users through locale, keyboard layouts, user accounts, and theme preferences.

## Verification & Unit Testing
- **Test Status**: All 12 unit tests passing under `cargo test`.
- **Memory Safety**: 100% safe Rust without external runtime dependencies.
