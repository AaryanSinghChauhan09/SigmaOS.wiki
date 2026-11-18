# Running SigmaOS Directly (`./run.sh` & Zero-Friction Launch)

## Problem Root Cause & Resolution
Previously, running `./run.sh` directly on Linux Mint attempted to silently spawn a WebKit2/Chrome graphical window in the background if `DISPLAY` was detected. If the user executed `./run.sh` in their terminal, it would appear as though "nothing happened" or that SigmaOS "didn't work at all".

To fix this, **`./run.sh` now defaults directly to the interactive SigmaOS Sovereign Workstation Menu (`sigmaos-launch`)**, providing zero-friction instant feedback inspired by **Arch Linux's `archinstall`** and **Omarchy's terminal status controls**.

---

## Instant Execution Options

### 1. Default Interactive Menu (Recommended)
Simply run:
```bash
cd ~/SigmaOS
./run.sh
```
Or from any directory:
```bash
sigmaos-launch
```
This immediately renders an interactive terminal dashboard allowing you to:
- Switch to the **Omarchy Aesthetic Persona** (Hyprland + Wallust)
- Switch to the **Arch Minimalist Persona** (Pacman + Rolling Release)
- Simulate **Pacman -Syu** updates
- Query the **Arch User Repository (AUR v5)**
- Browse **Wallust Themes** (Catppuccin Mocha, Nord, Gruvbox, etc.)
- Run the **Omarchy Doctor** diagnostic suite
- Drop into a live interactive shell session

---

### 2. Live Interactive Shell
To drop straight into an interactive shell with `pacman`, `sigpkg`, and `omarchy` commands in your PATH:
```bash
sigmaos-interactive
```

---

### 3. Direct Persona Launchers
```bash
./run.sh --omarchy   # Activate Omarchy Wayland aesthetic layer & interactive shell
./run.sh --arch      # Activate Arch minimalist rolling release layer & interactive shell
./run.sh --doctor    # Run 14-point system diagnostics
./run.sh --gui       # Launch graphical desktop environment window
```

---

## 4. Architecture Reference
For deep technical architecture of the interactive runtime, transparent command dispatcher, ALPM bridge, and persona shells, see:
- [Interactive Arch & Omarchy Live Runtime Architecture](Interactive-Arch-Omarchy-Live-Runtime-Architecture.md)
- [GUI Desktop Architecture](GUI-Desktop-Architecture.md)

---

## 5. Quick Reference — All Make Targets

| Target | Description |
|--------|-------------|
| `make launch` | Interactive TUI dashboard (sigmaos-launch) |
| `make gui` | GTK3 + WebKit2 graphical desktop |
| `make desktop` | Alias for `make gui` |
| `make tray` | System tray indicator (background) |
| `make install` | Install .desktop entry + icon to `~/.local` |
| `make diagnose` | Run 14-point startup health diagnostics |
| `make arch` | Arch minimalist persona shell |
| `make omarchy` | Omarchy aesthetic persona shell |
| `make mint` | Linux Mint ergonomic persona shell |
| `make launch-check` | Full launch readiness validation |
| `make check` | Cargo compilation check |

