# SigmaOS GUI Desktop Architecture

> Sovereign graphical desktop inspired by **Omarchy Linux** aesthetics and **Arch Linux** engineering discipline.

---

## Overview

SigmaOS ships a fully-native graphical desktop that runs directly on your existing X11/Wayland session — no virtual machine required. It uses a layered fallback chain so it always finds the best renderer available on the host.

```
./run.sh --gui   OR   make gui   OR   sigmaos gui
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│  1. GTK3 + WebKit2 4.1 Window  ← PREFERRED (native OS feel) │
│  2. Pure GTK3 Native App        ← Fallback if WebKit2 fails  │
│  3. Chrome --app=file://        ← Standalone app window      │
│  4. Firefox --new-window        ← Last browser fallback      │
│  5. Terminal REPL (sigmaos)     ← No DISPLAY detected        │
└─────────────────────────────────────────────────────────────┘
```

---

## Launch Methods

| Command | Description |
|---------|-------------|
| `./run.sh --gui` | Zero-friction GUI launch (auto-detects best renderer) |
| `make gui` | Same via Makefile |
| `make desktop` | Alias for `make gui` |
| `sigmaos gui` | From inside the SigmaOS REPL |
| `python3 scripts/sigmaos_gui.py` | Direct Python invocation |
| `python3 scripts/sigmaos_native_app.py` | Pure GTK3 desktop only |

---

## Layer 1: GTK3 + WebKit2 Desktop Window

**File:** `scripts/sigmaos_gui.py`

The primary window uses **GTK3 + WebKit2 4.1** to render the HTML desktop shell (`ui/desktop/index.html`) as a native OS window. Key settings:

```python
settings = WebKit2.Settings()
settings.set_enable_javascript(True)
settings.set_enable_webgl(True)
settings.set_allow_file_access_from_file_urls(True)       # Required for file:// URI
settings.set_allow_universal_access_from_file_urls(True)  # Required for local assets
```

> [!IMPORTANT]
> `allow_file_access_from_file_urls` must be `True` or the HTML desktop will render blank — WebKit2 blocks cross-origin `file://` requests by default.

**Window size:** 1280 × 820, centered  
**Title:** `󰣇 SigmaOS Sovereign Desktop (Arch & Omarchy Edition)`

---

## Layer 2: Pure GTK3 Native App

**File:** `scripts/sigmaos_native_app.py`

A fully self-contained GTK3 desktop interface — no WebKit2 required. Features:

- **Catppuccin Mocha** colour palette throughout (CSS applied via `Gtk.CssProvider`)
- **Action toolbar** with one-click buttons:
  - `󰄛 Omarchy Persona` → runs `sigmaos --omarchy`
  - `󰣇 Arch Persona` → runs `sigmaos --arch`
  - `󰚰 AUR Hyprland Query` → runs `sigpkg aur hyprland`
  - `󰏘 Wallust Themes` → runs `omarchy theme list`
  - `󰮯 Pacman Update` → runs `sigpkg update`
  - `󰀻 Omarchy Doctor` → runs `omarchy doctor`
  - `󰒋 System Status` → runs `sigmaos --status`
- **Terminal output view** (monospaced, dark background, scrollable)
- **Interactive command bar** at bottom — type any shell command and press Enter / "Execute"
- **Async command execution** — commands run in background threads; UI stays responsive
- **Auto startup diagnostics** — 600ms after launch, runs the 14-point health check

```
╔══════════════════════════════════════════════════════════════════════════════╗
║                 SIGMAOS SOVEREIGN DESKTOP RUNTIME                            ║
╚══════════════════════════════════════════════════════════════════════════════╝
  [action toolbar]
  [terminal output scrollview]
  [󰣇 sigmaos> ___________________________] [Execute]
```

---

## Startup Diagnostics Engine

**File:** `scripts/sigmaos_startup_diagnostics.py`  
**Command:** `make diagnose` or `python3 scripts/sigmaos_startup_diagnostics.py`

Runs 14 health checks at startup:

| Check | What is verified |
|-------|-----------------|
| Rust/Cargo toolchain | `rustc --version` |
| SigmaOS REPL binary | `bin/sigmaos` exists and is executable |
| SigmaOS Launcher | `bin/sigmaos-launch` exists and is executable |
| ALPM bridge | `sigmaos-arch` on PATH |
| sigpkg helper | `sigpkg` on PATH |
| pacman ALPM wrapper | sigpkg responds |
| AUR v5 RPC | Live query to `aur.archlinux.org/rpc/v5` |
| GTK3 | Python `gi` import of Gtk 3.0 |
| WebKit2 4.1 | Python `gi` import of WebKit2 4.1 |
| DISPLAY / X11 | `DISPLAY` environment variable set |
| SigmaOS UI HTML | `ui/desktop/index.html` present |
| Nerd Fonts | `fc-list` returns at least one Nerd Font |
| neofetch / fastfetch | On PATH |
| google-chrome | On PATH |

Expected output on a healthy system:
```
  Results: 14 PASS  0 WARN  0 FAIL
```

---

## System Tray Indicator

**File:** `scripts/sigmaos_tray.py`  
**Command:** `make tray`

A GTK3 `StatusIcon` that lives in the system notification area and provides:

- **Left-click** → opens the GUI desktop
- **Right-click menu:**
  - Open SigmaOS Desktop
  - Open Terminal REPL
  - Omarchy / Arch Persona (output window)
  - Pacman Update (dry), AUR Search
  - Doctor / Health Check
  - System Status
  - About SigmaOS
  - Quit

> [!NOTE]
> The tray runs as a background process (`make tray` backgrounds it). It stays alive for the duration of the desktop session.

---

## Desktop Entry (.desktop file)

**File:** `scripts/install_desktop_entry.sh`  
**Command:** `make install`

Installs SigmaOS into the system application launcher:

```bash
make install
```

This places:
- `~/.local/share/applications/sigmaos.desktop` — application launcher entry
- `~/.local/share/icons/hicolor/scalable/apps/sigmaos.svg` — Catppuccin Σ icon

Right-click actions registered:
- **Open SigmaOS Desktop** (default)
- **Open Terminal REPL**
- **Arch Persona**
- **Omarchy Persona**
- **Run Health Diagnostics**

---

## Xephyr Nested Session Mode

**File:** `scripts/launch_xephyr_desktop.sh`

For testing a fully isolated nested X11 desktop:

```bash
# WebKit2 mode (renders HTML desktop in Xephyr window)
bash scripts/launch_xephyr_desktop.sh webkit

# Native GTK3 mode (pure Python app in Xephyr window)
bash scripts/launch_xephyr_desktop.sh native
```

Xephyr opens a 1280×800 window hosting an independent X11 display (`:99` by default), then launches the selected SigmaOS UI inside it.

---

## Arch / Omarchy Design Inspirations

| Feature | Inspiration |
|---------|-------------|
| Catppuccin Mocha colour palette | Omarchy default theme (Wallust) |
| Waybar-style top header bar | Omarchy Waybar config |
| Native WebKit2 window (not Electron) | Arch minimalism — no bloat |
| `make gui` / `make install` targets | Arch PKGBUILD simplicity |
| Async non-blocking command execution | Arch's efficient process model |
| Rolling health diagnostics (`make diagnose`) | Omarchy `doctor` command |
| Nerd Font icons throughout | Omarchy terminal aesthetic |
| Fallback chain (GTK3 → Chrome → Firefox → REPL) | Arch's "do it yourself" resilience |

---

## Troubleshooting

**Window opens but HTML desktop is blank:**
```bash
# Test WebKit2 file:// loading directly
python3 -c "
import gi; gi.require_version('Gtk','3.0'); gi.require_version('WebKit2','4.1')
from gi.repository import Gtk, WebKit2, GLib
w=Gtk.Window(); s=WebKit2.Settings()
s.set_allow_file_access_from_file_urls(True)
s.set_allow_universal_access_from_file_urls(True)
wv=WebKit2.WebView.new_with_settings(s)
wv.load_uri('file:///home/$(whoami)/SigmaOS/ui/desktop/index.html')
w.add(wv); w.show_all(); GLib.timeout_add(5000, Gtk.main_quit); Gtk.main()"
```

**No DISPLAY detected (SSH/headless):**
SigmaOS automatically falls back to the terminal REPL (`bin/sigmaos`).

**GTK3 or WebKit2 not installed:**
```bash
sudo apt install python3-gi gir1.2-webkit2-4.1 gir1.2-gtk-3.0
```

**`make gui` doesn't open a window:**
Run `make diagnose` first to check all prerequisites.

---

## Related Pages

- [Interactive Arch & Omarchy Live Runtime Architecture](Interactive-Arch-Omarchy-Live-Runtime-Architecture.md)
- [Zero-Friction Execution and Runtime Guide](Zero-Friction-Execution-and-Runtime-Guide.md)
- [Running SigmaOS on Host Linux](Running-SigmaOS-on-Host-Linux-Mint.md)
