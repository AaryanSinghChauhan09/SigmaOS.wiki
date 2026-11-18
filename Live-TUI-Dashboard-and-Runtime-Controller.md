# Live TUI Dashboard & Runtime Controller Subsystem

## Overview
SigmaOS incorporates a lightweight Terminal User Interface (TUI) dashboard engine (`arch_omarchy_live_tui_v35.rs`). Inspired by `archinstall`'s clean terminal navigation and Omarchy's telemetry status widgets, this subsystem displays real-time health indicators, persona switching controls, and storage diagnostics.

## Features & Implementation

### 1. Unified Telemetry Model
Tracks system health indicators across both CLI and graphical layers:
- **Active Persona Tracking**: `Arch Linux Minimalist`, `Omarchy Aesthetic`, or `SigmaOS Sovereign`.
- **Btrfs Storage Status**: Live free space reporting on root partition (`/`).
- **Rolling Upgrade Monitor**: Detects pending ALPM / pacman packages (`checkupdates`).
- **Wayland & Audio Engine Indicators**: Monitors Hyprland compositor instance signatures and PipeWire node statuses.

### 2. High-Performance ANSI Rendering
Generates zero-overhead UTF-8 box-drawing dashboard frames without requiring heavy curses or C ncurses bindings.

## Verification
- **Unit Testing**: 2 AAA tests passing under Rust 2021.
- **Safety**: Safe Rust code without external dependencies.
