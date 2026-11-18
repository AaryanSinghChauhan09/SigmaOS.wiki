# Interactive Arch & Omarchy Live Runtime Architecture

## Overview
SigmaOS incorporates a multi-tier runtime architecture modeled directly on **Arch Linux's minimalist packaging substrate (ALPM)** and **Omarchy's dynamic aesthetic Wayland desktop philosophy**.

Users running SigmaOS on host Linux systems (Debian, Ubuntu, Linux Mint, CachyOS, Fedora, Arch) can now run and interact with SigmaOS through three complementary operational modes without requiring virtualization:

```
┌────────────────────────────────────────────────────────────────────────┐
│                      SIGMAOS SOVEREIGN RUNTIME                         │
├────────────────────────────────────────────────────────────────────────┤
│ 1. Turnkey CLI REPL     │ `sigmaos`          - Unified Shell & Commands│
│ 2. Terminal Launcher    │ `sigmaos-launch`   - Archinstall / TUI Menu  │
│ 3. Build Interface      │ `make launch`      - Turnkey Makefile Target │
│ 4. Live Persona Shells  │ `omarchy` / `arch` - Subshell Environments   │
│ 5. Desktop GUI Window   │ `sigmaos gui`      - Catppuccin / Omarchy UI │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 1. Transparent Command Execution Layer (`sigmaos`)

Previously, running `sigmaos` entered a rigid command loop that returned `Unknown command` for any command not hardcoded in the loop (e.g. `ls`, `pacman -Syu`, `uname`, `cat`).

### Architecture Update:
The `sigmaos` binary now features a bidirectional command dispatcher with transparent Unix fallback:
- **Built-in Sovereign Commands**:
  - `omarchy`: Launches the interactive Omarchy aesthetic shell session.
  - `arch`: Launches the interactive Arch Linux minimalist shell session.
  - `mint`: Launches the ergonomic Linux Mint desktop persona.
  - `pacman <args>`: Directly routed to the native Arch ALPM bridge (`sigpkg pacman`).
  - `sigpkg <args>`: Package management operations (install, search, update, aur, rankmirrors, mkinitcpio).
  - `aur <query>`: Queries Arch User Repository (AUR v5 RPC API).
  - `yay` / `paru`: Invokes AUR helper operations.
  - `doctor`: Runs 14-point Omarchy system diagnostics health check.
  - `fastfetch` / `neofetch`: Renders sovereign workstation fetch banner.
  - `gui` / `desktop`: Spawns graphical desktop window.
  - `cd <dir>`: Updates process current working directory.
- **Transparent Unix Fallback**:
  - Any standard Unix command (`ls`, `cat`, `grep`, `pwd`, `uname`, `whoami`, `ps`, `git`, `python3`) executes transparently through `bash -c "$cmd"`.

---

## 2. Live Interactive Persona Shells

When selecting the **Omarchy Persona** or **Arch Persona**, SigmaOS drops into a customized live interactive subshell session with persona-tailored prompts, aliases, and environment variables:

### Omarchy Persona (`sigmaos --omarchy` or `omarchy`)
- **Prompt**: `󰣇 omarchy:~$ ` (Catppuccin Mocha aesthetic)
- **Environment**:
  - `SIGMAOS_PERSONA="omarchy"`
  - `XDG_CURRENT_DESKTOP="Hyprland"`
  - `XDG_SESSION_TYPE="wayland"`
- **Active Aliases**:
  - `pacman` -> `sigpkg pacman`
  - `yay` / `paru` -> `sigpkg`
  - `aur` -> `sigpkg aur`
  - `doctor` -> `omarchy doctor`
  - `theme` -> `omarchy theme`
  - `update` -> `sigpkg update`
  - `aether` -> `nvim`

### Arch Linux Persona (`sigmaos --arch` or `arch`)
- **Prompt**: `[arch@sigmaos ~]$ ` (Minimalist TTY style)
- **Environment**:
  - `SIGMAOS_PERSONA="arch"`
  - `PACKAGE_MANAGER="pacman"`
- **Active Aliases**:
  - `pacman` -> `sigpkg pacman`
  - `yay` / `paru` -> `sigpkg`
  - `aur` -> `sigpkg aur`
  - `doctor` -> `sigpkg doctor`
  - `checkupdates` -> `sigpkg checkupdates`
  - `mkinitcpio` -> `sigpkg mkinitcpio`
  - `archinstall` -> `sigpkg archinstall`
  - `pactree` -> `sigpkg tree`
  - `update` -> `sigpkg update`

Typing `exit` inside any persona session returns cleanly to the parent workstation controller.

---

## 3. Turnkey Launcher (`sigmaos-launch`)

The turnkey launcher provides an Archinstall-inspired interactive TUI:
```
┌────────────────────────────────────────────────────────────────────────────┐
│  󰣇 SIGMAOS SOVEREIGN WORKSTATION (Arch Rolling + Omarchy Hyprland)       │
├────────────────────────────────────────────────────────────────────────────┤
│ Active Persona  : Omarchy Aesthetic (Hyprland / Wallust)                   │
│ Substrate Core  : Arch Linux ALPM v7 Engine + Btrfs Subvolumes              │
│ Desktop Aesthetic: Omarchy Catppuccin Mocha · Wallust · Starship Prompt     │
└────────────────────────────────────────────────────────────────────────────┘

Operational Commands & Workflows:
  1) Omarchy Persona        - Switch to Omarchy Hyprland & Wallust aesthetic
  2) Arch Persona           - Switch to minimal Arch Linux rolling release environment
  3) Pacman Update (Syu)    - Synchronize Arch rolling release packages
  4) AUR Search             - Query Arch User Repository (AUR v5 RPC)
  5) Wallust Themes         - List dynamic wallpaper & palette themes
  6) Omarchy Doctor         - Run 14-point diagnostic system health checks
  7) Launch Live Shell      - Enter live interactive shell with pacman/omarchy tools
  8) Verify Subsystems      - Execute sovereign complete readiness test
  0) Launch GUI Desktop     - Open SigmaOS Sovereign Graphical Desktop Window
  9) Exit                   - Return to host shell
```

Non-interactive invocation (e.g. in CI pipelines or piped input) prints the header and options without blocking on stdin.

---

## 4. Verification and Parity Matrix

The test suite validates the integration across all layers:
- `scripts/sovereign_arch_omarchy_v36_complete_readiness_test.sh`: 18/18 subsystem checks pass.
- `scripts/check_launch_ready.sh`: 22 launch readiness checks pass with 0 failures.
- `sigmaos-arch` ALPM v7 bridge: verified for pacman syntax passthrough (`-Syu`, `-S`, `-Ss`, `-Qs`, `-Rns`, `aur`, `doctor`).
