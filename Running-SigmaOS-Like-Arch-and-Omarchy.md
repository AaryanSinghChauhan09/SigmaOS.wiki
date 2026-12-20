# How to Run & Experience SigmaOS (Just Like Arch & Omarchy)

## Overview

SigmaOS gives you multiple execution modes depending on how you want to run it:

1. **Graphical Desktop Mode** — Full WebKit2 desktop with window management and icons.
2. **Native GTK3 Mode** — Lightweight native fallback without WebKit2 dependency.
3. **Direct Terminal / CLI Mode** — Run `sigmaos` or `omarchy` directly from your terminal.
4. **Bootable VM / ISO Mode** — Boot the actual ISO in QEMU.

---

## Quick Start — Launch the GUI

```bash
cd ~/SigmaOS
./run.sh --gui
```

### What to Expect

When the GUI opens you will see:

- A dark desktop with a grid of application icons (Terminal, Files, Settings, etc.)
- A taskbar/dock at the bottom
- **Click the Terminal icon** to open an interactive terminal window inside the desktop
- The terminal auto-opens on startup — if it does not appear, click the **Terminal** icon on the desktop

---

## 1. Graphical Desktop Mode

### Full WebKit2 Desktop (default)

```bash
cd ~/SigmaOS
./run.sh --gui
```

### Native GTK3 Fallback

If WebKit2 is unavailable or you want a lighter experience:

```bash
./run.sh --native
# or directly:
python3 scripts/sigmaos_native_app.py
```

---

## 2. CLI / Terminal Persona

```bash
# Run the Arch Linux persona
sigmaos arch

# Run the Omarchy aesthetic persona
sigmaos omarchy
# or simply:
omarchy
```

The Omarchy persona activates:
- Hyprland dynamic tiling profile
- Wallust wallpaper/theme engine
- Waybar status bar
- Kitty + Starship terminal configs

---

## 3. System Health Doctor

```bash
make doctor
# or:
python3 scripts/sigmaos_startup_diagnostics.py
# or:
omarchy doctor
# or:
sigmaos --check
```

---

## 4. Dependency Setup

### Install All Dependencies

```bash
make install-deps
```

This installs Python GTK3/WebKit2 bindings and other runtime dependencies.

### Font Setup (Nerd Fonts)

Install JetBrains Mono Nerd Font for proper icon rendering in the GUI:

```bash
make fonts
# or manually:
sudo apt install fonts-jetbrains-mono
```

> **Note:** Without Nerd Fonts, icons in the terminal and desktop will render as Unicode boxes (□). The `make fonts` command installs the full JetBrains Mono Nerd Font.

---

## 5. Troubleshooting

### If GUI Shows Blank / Broken Content

This is usually caused by missing WebKit2 dependencies or sandbox restrictions.

**Step 1:** Install dependencies:
```bash
make install-deps
# or manually:
sudo apt install python3-gi gir1.2-webkit2-4.1
```

**Step 2:** If the window is still blank, disable the WebKit2 sandbox:
```bash
WEBKIT_DISABLE_SANDBOX_THIS_IS_DANGEROUS=1 python3 scripts/sigmaos_gui.py
```

**Step 3:** If WebKit2 is unavailable, use native mode:
```bash
./run.sh --native
```

### If Icons Show as Unicode Boxes

Nerd Fonts are not installed. Run:
```bash
make fonts
```

### Full Diagnostics

```bash
make doctor
```

---

## 6. Running as a Bootable OS in QEMU

```bash
cd ~/SigmaOS
./run.sh --qemu
```

Boots `build/sigmaos-desktop-preview.iso` in QEMU with Limine/GRUB, kernel handoff, and installer wizard.

---

## 7. Package Management (Pacman & AUR syntax)

SigmaOS translates native Arch commands through `sigpkg`:

```bash
# Update the system (rolling upgrade)
pacman -Syu

# Install packages
pacman -S hyprland waybar kitty

# Query Arch User Repository
sigpkg aur neovim
```

---

## See Also

- [GUI-Quick-Start-and-Troubleshooting](GUI-Quick-Start-and-Troubleshooting.md) — Detailed GUI troubleshooting reference
- [Omarchy-Desktop-Parity](Omarchy-Desktop-Parity.md) — What SigmaOS implements from Omarchy
- [Zero-Friction-Execution-and-Runtime-Guide](Zero-Friction-Execution-and-Runtime-Guide.md) — Full runtime architecture
