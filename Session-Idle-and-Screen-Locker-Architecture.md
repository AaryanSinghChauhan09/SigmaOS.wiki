# Session Idle & Screen Locker Subsystem

## Overview
SigmaOS incorporates an automated session power-saving and screen locking engine (`arch_omarchy_session_lock_v35.rs`). Inspired by Omarchy's integrated **Hypridle + Hyprlock** suite and Arch Linux's `ext-session-lock-v1` Wayland protocol, this subsystem manages idle timeouts, DPMS display standby, and secure lockscreen engagement.

## Automated Timeout Stages

| Timeout | Action Dispatched | Stage |
|---|---|---|
| **2.5 minutes (150s)** | `brightnessctl -s set 10` | Dims screen backlight to 10% (restores on user activity) |
| **5.0 minutes (300s)** | `hyprlock` | Engages secure PAM graphical lockscreen |
| **5.5 minutes (330s)** | `hyprctl dispatch dpms off` | Puts external and internal displays into low-power sleep |
| **10.0 minutes (600s)** | `systemctl suspend` | Triggers system RAM suspend state (`before-sleep` lock active) |

## Verification
- **Unit Testing**: 3 AAA unit tests passing under Rust 2021.
- **Safety**: Safe code without external C runtime dependencies.
