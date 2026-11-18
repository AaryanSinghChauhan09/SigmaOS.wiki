# DRM Display Hotplug & Multi-Monitor Layout Subsystem

## Overview
SigmaOS incorporates a dynamic display hotplug and multi-monitor geometry engine (`arch_omarchy_hotplug_display_v35.rs`). Inspired by Omarchy's automatic multi-display arrangement and Arch Linux's `kanshi` / `wlr-randr` configurations, this subsystem automatically handles external monitors, resolution changes, and HiDPI scaling.

## Features & Implementation

### 1. Automatic HiDPI Detection & Scaling
- Automatically detects 4K UHD resolutions (width >= 3840 or height >= 2160) and calculates precise fractional or integer 2.0x scaling to ensure crisp interface scaling on high-density panels.
- Preserves 1.0x native rendering for standard 1080p and 1440p displays.

### 2. Multi-Monitor Coordinate & Offset Calculation
- Dynamically calculates pixel offsets across horizontal and vertical display arrays:
  ```
  monitor = DP-1, 1920x1080@144, 0x0, 1.00
  monitor = HDMI-A-1, 1920x1080@60, 1920x0, 1.00
  ```
- Compensates for display scaling in coordinate mapping to prevent window overlapping or unreachable dead zones between screens.

## Verification
- **Unit Testing**: 3 AAA unit tests passing under Rust 2021.
- **Safety**: Safe code without external C runtime dependencies.
