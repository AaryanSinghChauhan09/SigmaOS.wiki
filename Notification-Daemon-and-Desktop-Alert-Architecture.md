# Notification Daemon & Desktop Alert Subsystem

## Overview
SigmaOS incorporates a lightweight desktop notification server and policy router (`arch_omarchy_notification_daemon_v35.rs`). Inspired by Omarchy's **Mako / SwayNC** notification stack and Arch Linux's `org.freedesktop.Notifications` D-Bus standard, this subsystem coordinates on-screen alerts, actions, and priority filtering.

## Features & Implementation

### 1. Urgency Levels & Prioritization
- **`Low`**: Passive notifications (e.g., volume change, track playback).
- **`Normal`**: Standard application messages (e.g., chat messages, theme updates).
- **`Critical`**: High-urgency alerts (e.g., battery low <= 5%, thermal limits).

### 2. Do-Not-Disturb (DND) Filtering
- When DND is toggled, non-critical alerts (`Low` and `Normal`) are suppressed from stealing focus.
- `Critical` alerts automatically bypass DND filters to ensure system stability and user awareness.

## Verification
- **Unit Testing**: 3 AAA unit tests passing under Rust 2021.
- **Safety**: Safe code without external C runtime dependencies.
