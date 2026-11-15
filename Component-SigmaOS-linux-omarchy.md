# SigmaOS-linux-omarchy

This page documents the `SigmaOS-linux-omarchy` component in the SigmaOS ecosystem.

## Repository

- [https://github.com/AaryanSinghChauhan09/SigmaOS-linux-omarchy](https://github.com/AaryanSinghChauhan09/SigmaOS-linux-omarchy)

## Description

The official Omarchy desktop integration layer and orchestration daemon for SigmaOS. Exposes the `omarchy-shell` binary executable for Wayland compositor orchestration, dynamic palette theming, keybind generation, and desktop service control.

## Subsystems & Features

- **Omarchy Command Surface:** Command parser (`parse_command`) supporting `theme`, `refresh`, `install`, `update`, `menu`, `restart`, `lock`, `screenshot`, `open`, and `config`.
- **Hyprland Keybinding Generator:** Dynamic keybind compiler (`render_binds`) mapping Omarchy default navigation and application shortcuts directly into valid `hyprland.conf` syntax.
- **Dynamic Palette Orchestration:** `OmarchyShell` state machine with ordered theme cycling (`cycle_theme`), next/prev theme traversal, and Wallust theme application.
- **Native Service Integration:** Seamless command execution to `sigpkg`, `wofi`, `hyprlock`, and media capture backends.

## CLI Executable (`omarchy-shell`)

```bash
# Manage themes
omarchy-shell theme list
omarchy-shell theme set tokyo-night
omarchy-shell theme next

# Output generated Hyprland keybinds
omarchy-shell binds

# Refresh desktop aesthetics
omarchy-shell refresh
```

## Architecture & Verification

- **Language:** Rust (`#![forbid(unsafe_code)]`, zero external runtime dependencies).
- **Tests:** 6 comprehensive unit tests passing with zero warnings.
- **Branch:** `main` (single canonical branch, 0 open PRs).
