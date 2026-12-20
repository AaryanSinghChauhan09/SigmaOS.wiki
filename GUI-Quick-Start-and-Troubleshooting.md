# SigmaOS GUI — Quick Start & Troubleshooting

## Launch Methods

| Method | Command | Description |
|--------|---------|-------------|
| Turnkey Auto-Launch | `./run.sh`, `sigmaos`, `make run`, `make launch` | Automatically opens GUI if DISPLAY/WAYLAND active, else TUI |
| Omarchy Persona Desktop | `./run.sh --omarchy` or `sigmaos --omarchy` | Launches GUI with Catppuccin Mocha theme & Hyprland bindings |
| Arch Linux Persona | `./run.sh --arch` or `sigmaos --arch` | Launches GUI with Minimalist Arch rolling-release theme |
| Linux Mint Persona | `./run.sh --mint` or `sigmaos --mint` | Launches GUI with Mint-Y Emerald ergonomic layout |
| Full WebKit2 Desktop | `./run.sh --gui`, `make gui`, or `sigmaos-gui` | Full sovereign desktop with IPC bridge and window manager |
| Native GTK3 App | `./run.sh --native`, `make gui-native`, or `sigmaos-native` | Pure GTK3 dashboard with Neofetch, Doctor, and ALPM controls |
| Sovereign Web Desktop | `./run.sh --web`, `make gui-web`, or `sigmaos-gui --web` | Starts local HTTP REST server + opens in any browser |
| Browser App Window | `./run.sh --browser` or `make gui-browser` | Opens dedicated Chrome/Chromium application window |
| Isolated Sandbox Desktop | `sigmaos-sandbox sigmaos-gui` | Runs full GUI inside unprivileged bwrap sandbox container |
| Direct Desktop Symlink | `sigmaos-desktop` or `sigmaos-desktop --native` | Fast launcher installed directly in `~/.local/bin/` |
| Direct Script | `python3 scripts/sigmaos_gui.py` | Direct GTK3+WebKit2 engine execution |
| System Health Doctor | `sigmaos-doctor` or `./run.sh --doctor` | 39-point Omarchy-inspired health audit |
| Interactive Shell | `sigmaos-interactive` | Interactive shell with ALPM aliases (pacman, yay, aur) |
| Terminal REPL / TUI | `./run.sh --cli` or `bin/sigmaos-launch` | Interactive terminal shell & persona switcher |
| Kernel Multiboot Desktop | `make iso-stub && make run-stub` | Boots bare-metal VGA Graphical Desktop in QEMU |

### 1. Full WebKit2 Desktop

```bash
cd ~/SigmaOS
./run.sh --gui
```

The WebKit2 desktop renders a full HTML/CSS/JS desktop environment inside a GTK window. Features:
- Icon grid with clickable application launchers
- Windowed terminal with real shell IPC bridge
- Dynamic theming (Catppuccin Mocha, Tokyo Night, Nord, Gruvbox)
- Hyprland keybinding reference overlay

### 2. Native GTK3 Desktop App

```bash
./run.sh --native
# or:
make gui-native
```

A lightweight pure GTK3 app that does not require WebKit2. Ideal for low-memory, embedded, or software-rasterized environments. Includes:
- Real-time CPU, RAM, and system telemetry tickers
- Diagnostic health panel and 39-point doctor audit
- Terminal command output view and package management triggers

### 3. Sovereign Web Desktop (Universal Browser Mode)

```bash
./run.sh --web
# or:
make gui-web
```

Starts an asynchronous local HTTP REST server (`http://127.0.0.1:8888`) serving the entire SigmaOS GUI desktop and opens it in your default web browser:
- **Universal REST IPC**: Executes all terminal and shell commands via `POST /api/exec` with real process execution.
- **Live Telemetry Stream**: Polls `/api/telemetry` for live CPU and RAM stats.
- **Zero Dependencies**: Requires only Python 3 stdlib (`http.server`, `socketserver`, `json`). Works on any OS, headless servers with SSH port forwarding, WSL2, or Docker containers.

### 4. Dedicated Browser Application Window

```bash
./run.sh --browser
# or:
make gui-browser
```

Launches Google Chrome or Chromium in dedicated `--app` mode, giving a borderless, full-screen desktop window powered by hardware-accelerated Blink/V8.

### 5. Terminal REPL Fallback

```bash
./run.sh
# or
./bin/sigmaos
```

Drops into the SigmaOS CLI REPL with Arch and Omarchy personas available.

---

## Common Issues & Fixes

### "GUI launches but shows blank/broken content"

**Cause:** Missing WebKit2 packages, or the sandbox is blocking resource loads.

**Fix 1 — Install dependencies:**
```bash
make install-deps
# or manually:
sudo apt install python3-gi gir1.2-webkit2-4.1
```

**Fix 2 — Disable WebKit2 sandbox:**
```bash
WEBKIT_DISABLE_SANDBOX_THIS_IS_DANGEROUS=1 python3 scripts/sigmaos_gui.py
```

**Fix 3 — Use native mode:**
```bash
./run.sh --native
```

---

### "Terminal window not visible on launch"

The terminal auto-opens on startup via a `DOMContentLoaded` handler. If it does not appear:

1. Click the **Terminal** icon on the desktop.
2. Check the browser console for JS errors (if running debug mode).
3. Verify the IPC bridge injected correctly — the window title should read **"SigmaOS — Sovereign Desktop"**.

---

### "Unicode boxes / squares instead of icons"

**Cause:** Nerd Fonts or JetBrains Mono fonts are not installed.

**Fix (Zero-Root / User-Space):**
```bash
mkdir -p ~/.local/share/fonts
# Download JetBrains Mono & Symbols Nerd Font
curl -Lfs "https://github.com/JetBrains/JetBrainsMono/raw/master/fonts/ttf/JetBrainsMono-Regular.ttf" -o ~/.local/share/fonts/JetBrainsMono-Regular.ttf
curl -Lfs "https://github.com/ryanoasis/nerd-fonts/raw/master/patched-fonts/NerdFontsSymbolsOnly/SymbolsNerdFont-Regular.ttf" -o ~/.local/share/fonts/SymbolsNerdFont-Regular.ttf
fc-cache -f ~/.local/share/fonts/
```

Or via distro package manager:
```bash
sudo apt install fonts-jetbrains-mono
```

After installation, restart the GUI for fonts to take effect.

---

### "WebKit2 error on import" / `ModuleNotFoundError`

```bash
sudo apt install python3-gi gir1.2-webkit2-4.1
```

If `gir1.2-webkit2-4.1` is not available on your distro, try `gir1.2-webkit2-4.0`:
```bash
sudo apt install gir1.2-webkit2-4.0
```

---

### "GPU / hardware rendering warnings in console"

These are non-fatal. To suppress and force software rendering:
```bash
LIBGL_ALWAYS_SOFTWARE=1 WEBKIT_FORCE_SANDBOX=0 ./run.sh --gui
```

---

### "evaluate_javascript / run_javascript error"

This occurs when the WebKit2 version installed does not match the API expected by `sigmaos_gui.py`. The GUI automatically falls back to `run_javascript` when `evaluate_javascript` fails. If you still see this:

```bash
# Check WebKit2 version
python3 -c "import gi; gi.require_version('WebKit2','4.1'); from gi.repository import WebKit2; print('WebKit2 4.1 OK')"
# If that fails, try 4.0:
python3 -c "import gi; gi.require_version('WebKit2','4.0'); from gi.repository import WebKit2; print('WebKit2 4.0 OK')"
```

Report the working version so the import can be pinned.

---

## Running the System Doctor

The Omarchy-style doctor script runs a comprehensive 39-point system health inspection:

```bash
# Direct standalone binary:
sigmaos-doctor
# Or via omarchy CLI:
omarchy doctor
# Or inside the bubblewrap sandbox:
sigmaos-sandbox sigmaos-doctor
# Or via make:
make doctor
```

**Inside the Graphical Desktop:**
Open the **Doctor** window (`🩺`) from the icon grid or dock, and click the **`⚡ Run Live 39-Point Doctor Audit`** button to view real-time diagnostics streaming directly inside the GUI.

Doctor checks include:
- Python version (`>= 3.9`)
- GTK3 / GI bindings
- WebKit2 availability (4.1 → 4.0 fallback)
- Nerd Font installation
- Required Python packages
- Display server (X11 / Wayland) detection
- `DISPLAY` / `WAYLAND_DISPLAY` environment

---

## Environment Variables Reference

| Variable | Effect |
|----------|--------|
| `WEBKIT_DISABLE_SANDBOX_THIS_IS_DANGEROUS=1` | Disables WebKit2 process sandbox (fixes blank window) |
| `WEBKIT_FORCE_SANDBOX=0` | Alternative sandbox disable flag |
| `LIBGL_ALWAYS_SOFTWARE=1` | Forces software rendering (no GPU required) |
| `GDK_BACKEND=x11` | Forces GTK to use X11 (useful on XWayland) |
| `GSK_RENDERER=cairo` | Forces Cairo renderer for GTK4 compatibility |

---

## See Also

- [Running-SigmaOS-Like-Arch-and-Omarchy](Running-SigmaOS-Like-Arch-and-Omarchy.md) — Full setup and launch guide
- [Omarchy-Desktop-Parity](Omarchy-Desktop-Parity.md) — Omarchy-inspired features now in SigmaOS
- [Zero-Friction-Execution-and-Runtime-Guide](Zero-Friction-Execution-and-Runtime-Guide.md) — Runtime architecture deep-dive
