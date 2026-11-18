# Omarchy Wallust Dynamic Palette & PipeWire Audio Policy Engine

## Overview
SigmaOS incorporates a dynamic color harmony and low-latency audio policy engine (`omarchy_wallust_audio_v35.rs`), drawing inspiration from **Wallust / Matugen** dynamic palette extraction and modern **PipeWire / WirePlumber** audio routing in Arch Linux and Omarchy.

## Core Features

### 1. 16-Color Palette Generation & Templating
- **Dynamic CSS Variable Output**:
  - Automatically exports `@define-color base`, `@define-color accent`, `@define-color surface0` for instant live reload in Waybar.
- **Kitty Terminal Color Mapping**:
  - Generates full 16-color ANSI sequences (`color0` through `color15`) with matching background/foreground and cursor colors.
  - Default aesthetic reference: Catppuccin Mocha.

### 2. PipeWire Audio Policy & WirePlumber Control
- Models audio endpoints (`AudioSinkNode`) with precise volume management.
- Clamps volume safely between `0.0` (mute) and `1.50` (150% maximum safe boost).
- Synthesizes atomic `wpctl` command dispatches:
  - Volume: `wpctl set-volume <id> <val>`
  - Mute toggles: `wpctl set-mute <id> toggle`
- Tracks default sinks dynamically across HDMI, external DACs, and internal speakers.

## Verification
- **Unit Testing**: 4 passing AAA tests verified under Rust 2021.
- **Integration**: Re-exported in `SigmaOS::distro` namespace.
