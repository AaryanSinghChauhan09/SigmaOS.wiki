# SigmaOS PKGBUILD Packaging Standards (`omacom/omarchy-pkgs` Parity)

## 1. Overview
SigmaOS implements native Arch Linux ALPM package build scripts (`PKGBUILD`) for sovereign desktop components and utilities.

## 2. Packaged Components (`pkgs/`)
- `sigmaos-omarchy-shell`: Installs `omarchy-shell` orchestrator binary and creates the `omarchy` symlink.
- `sigmaos-desktop-meta`: Meta-package declaring hard dependencies on Hyprland, Waybar, Wallust, terminal emulators, and notification daemons.
- `sigmaos-wallust-themes`: Installs 16-color ANSI presets and dynamic template blocks.
- `sigmaos-tools-ttfx`: Compiles and installs the terminal text animation engine (`ttfx`).
- `sigmaos-tools-folio`: Compiles and installs the fast sovereign file manager (`folio`).

## 3. Build & Inspection
Standard `makepkg -si` compiles, runs AAA test suites, and registers binaries with the local pacman database.
