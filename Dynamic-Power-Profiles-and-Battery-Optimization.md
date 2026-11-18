# Dynamic Power Profiles & Battery Optimization Subsystem

## Overview
SigmaOS incorporates an automated power governor and dynamic refresh rate controller (`arch_omarchy_battery_power_v35.rs`). Inspired by Omarchy's mobile battery preservation profiles and Arch Linux's `power-profiles-daemon` / `auto-cpufreq` integrations, this subsystem optimizes performance and battery longevity in real time.

## Automated Power Profiles

| Mode | Trigger Condition | CPU Governor | Wayland Frame Rate | Display Backlight |
|---|---|---|---|---|
| **`performance`** | Connected to AC power | High Performance | 144 Hz (Fluid gaming & rendering) | 100% |
| **`balanced`** | Battery > 20% | Dynamic Balance | 60 Hz (Standard desktop rate) | 70% |
| **`power-saver`** | Battery <= 20% | Power Saving | 30 Hz (VFR reduced power mode) | 35% |

## Command Synthesis
- **CPU & Thermal Profile**: Automatically triggers `powerprofilesctl set <profile>`.
- **Backlight Control**: Dispatches hardware PWM adjustments via `brightnessctl set <pct>%`.

## Verification
- **Unit Testing**: 4 AAA unit tests passing under Rust 2021.
- **Safety**: Safe code without external C runtime dependencies.
