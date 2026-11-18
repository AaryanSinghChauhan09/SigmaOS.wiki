# XDG Desktop Portal & Wofi Application Indexer Subsystem

## Overview
SigmaOS incorporates a Freedesktop.org compliant XDG desktop parser and application launcher engine (`arch_omarchy_xdg_desktop_v35.rs`). Inspired by Arch Linux's `xdg-desktop-portal` architecture and Omarchy's **Wofi / Rofi** dynamic menu launcher, this subsystem provides application discovery, mime-type associations, and execution routing.

## Features & Implementation

### 1. Freedesktop `.desktop` File Parser & Serializer
- Robust parsing of standardized entry specifications:
  - `Name`, `GenericName`, `Exec`, `Icon`, `Terminal`, `Categories`.
- Ignores comment lines (`#`) and processes application groups cleanly.
- Exports conforming `.desktop` files for userspace application registries.

### 2. Wofi / Rofi Search Indexer
- Implements fuzzy and categorical search routing:
  - Matches queries against application names and category metadata (e.g. `Development`, `TerminalEmulator`, `WebBrowser`).
  - Powers Omarchy's `Super + D` application summoner overlay.

## Verification
- **Unit Testing**: 3 passing AAA tests verified under Rust 2021.
- **Safety**: Safe code without external dependencies.
