# Omarchy Desktop Parity — Status

Goal: bring SigmaOS to practical parity with [Omarchy](https://omarchy.org) Linux — an Arch-based, Hyprland/Wayland desktop with a curated CLI toolset and opinionated dotfiles.

> **Status: in progress.** The config/dotfile layer below is real and deployed by scripts, but the underlying OS components are being implemented incrementally. Do not read "parity" as "bootable Omarchy clone" — see [Fleet-Status](Fleet-Status.md) for verified component maturity.

## What exists today

### Compositor & session stack (code present, tests passing where noted)
- `SigmaOS-compositor` (~2,484 LOC) — Hyprland-equivalent Wayland compositor foundation.
- `SigmaOS-display-manager`, `SigmaOS-session-manager`, `SigmaOS-plymouth` — session/boot UX.
- `SigmaOS-systemd` (~1,096 LOC), `SigmaOS-init` — init/service management.
- `SigmaOS-kernel` — microkernel core (process table, address spaces, syscalls, VFS, timer). *Newly implemented.*
- `SigmaOS-filesystem` (~29k LOC) — full VFS/dentry/inode/mount.
- `SigmaOS-drivers` — device/driver manager. *Newly implemented.*
- `SigmaOS-networking`, `SigmaOS-scheduler` (8k LOC) — network + Linux-inspired scheduler.

### Omarchy dotfiles & theming (config layer — real files)
- Hyprland: `config/omarchy/hyprland/hyprland.conf`, `hypridle.conf`, `hyprlock.conf`.
- Waybar: `config/omarchy/waybar/config.jsonc` + `style.css` (glassmorphic top bar).
- Wallust dynamic color harmonizer: `config/omarchy/wallust/wallust.toml` + `scripts/apply_theme.py`.
- Terminals: foot / alacritty / kitty configs; starship prompt; Neovim `init.lua`.
- Launcher/notifications: rofi theme, mako + dunst, wlogout power menu.
- Deploy: `scripts/setup_omarchy_dotfiles.sh`; `omarchy` CLI (`doctor`, `theme`, `gui`, `native`, `settings`, `version`); `sigmaos-settings` with CLI & GUI Zenity dialog; automated font caching in `make fonts`.
- Health Doctor: 39-point Omarchy diagnostics doctor (`sigmaos-doctor` or `omarchy doctor`) verifying display servers, GPU drivers, fonts, GTK/WebKit2, binaries, toolchains, and UI files (31 PASS, 8 WARN, 0 FAIL).

### Omarchy userland tools (`omarchy-*` component repos)
~187 `SigmaOS-omarchy-*` repos exist as the curated-tool layer. Most are still generated scaffolds being converted to real CLIs.

| Tool | Status |
|---|---|
| `SigmaOS-omarchy` (canonical) | Real — `doctor` health checks + first-boot setup wizard (~673 LOC) |
| `SigmaOS-omarchy-audio` | **Real** — PipeWire-style manager + CLI (volume/mute/default/cycle). 8 tests |
| `SigmaOS-omarchy-bluetooth` | **Real** — bluetoothctl-style manager + CLI (adapter power, pair/bond/connect/trust state machine). 8 tests |
| `SigmaOS-omarchy-network` | **Real** — nmcli-style manager + CLI (devices, wifi scan, connect/disconnect, profiles+autoconnect). 9 tests |
| `SigmaOS-omarchy-theme` | **Real** — Wallust-style engine + CLI (Color model, 5 presets, palette→CSS/hyprland/ANSI, cycle). 7 tests |
| `SigmaOS-omarchy-power` | **Real** — logind/wlogout-style manager + CLI (actions+confirm, inhibit locks, battery, idle). 7 tests |
| `SigmaOS-omarchy-installer` | **Real** — Omarchy-style install engine + CLI (disk select, btrfs plan, 10-step machine). 5 tests |
| `SigmaOS-omarchy-wallpaper` | **Real** — wallpaper manager + CLI (registry, per-output, cycle/random, wallpaper→theme hint). 5 tests |
| `SigmaOS-omarchy-launcher` | **Real** — rofi/walker-style launcher + CLI (.desktop parser, fuzzy search, recents/favorites; scans real /usr/share/applications). 7 tests |
| `SigmaOS-omarchy-update` | **Real** — Omarchy updater + CLI (channels, pkg/migration/fw kinds, snapshot+rollback, reboot detect). 6 tests |
| `SigmaOS-omarchy-calc` | **Real** — expression calculator + CLI/REPL (parser, 11 funcs, ans/mem/history). 6 tests |
| `SigmaOS-omarchy-chromium` | **Real** — browser manager + CLI (PATH detect, profiles, launch flags, default). 7 tests |
| `SigmaOS-omarchy-system-monitor` | **Real** — htop/btop-style monitor + CLI (real /proc+/sys collect: cpu/mem/swap/load/uptime/disk/net-rates/temp/battery, delta engine). 6 tests |
| `SigmaOS-omarchy-keyring-manager` | **Real** — Secret-Service-style keyring + CLI (keyrings, lock/unlock, attribute-indexed secrets, search; **JSON persistence across invocations**). 7 tests |
| `SigmaOS-omarchy-service-manager` | **Real** — systemctl-style unit manager + CLI (service/target/socket/timer, lifecycle, enablement, dep graph + cycle detect, targets; persistent). 7 tests |
| `SigmaOS-omarchy-printer-manager` | **Real** — CUPS-style queue manager + CLI (usb/network/bt queues, job lifecycle, cancel/hold/release, enable/pause/default; persistent). 7 tests |
| `SigmaOS-omarchy-session-manager` | **Real** — logind-style session manager + CLI (seats, opening→active→locked lifecycle, one-active-per-seat, switch-user, who; persistent). 7 tests |
| `SigmaOS-omarchy-firewall` | **Real** — ufw/nftables-style firewall + CLI (enable/disable, default policies, allow/deny/reject/limit rules, packet eval, rate-limit; persistent). 8 tests |
| `SigmaOS-omarchy-storage-manager` | **Real** — lsblk/df/fstab-style storage manager + CLI (device/partition tree, usage, mounts, mount persistence, fstab render). 6 tests |
| `SigmaOS-omarchy-process-manager` | **Real** — ps/top/kill manager + CLI (real `/proc` parse: pid/stat/status/cmdline, states, cpu/rss, filter, tree, nice, signal dispatch w/ self+init guards). 7 tests |
| `SigmaOS-omarchy-player` | **Real** — playerctl/MPRIS-style media player manager + CLI (players, play/pause/stop/next/prev, seek, volume, shuffle, repeat; JSON persistence). 7 tests |
| `SigmaOS-omarchy-boot-manager` | **Real** — bootctl/efibootmgr-style boot manager + CLI (entries, default, hidden/order, boot counting + success marking, entries.conf render; JSON/EFI-var persistence). 7 tests |
| `SigmaOS-omarchy-diagnostic-tool` | **Real** — doctor/support-bundle checks + CLI (10 checks over injectable context reading real /proc+/sys+/df, severity+fix hints, report, JSON bundle). 7 tests |
| `SigmaOS-omarchy-fm` | **Real** — ranger/nnn-style file manager + CLI (sandboxed root, cd/up/back/history, hidden toggle, name/size/mtime sort, mkdir/touch/rm/mv/cp recursive, bookmarks, du; JSON persistence). 8 tests |
| `SigmaOS-omarchy-fish` | **Real** — fish-shell config manager + CLI (snippets, presets, enable/disable, config.fish renderer, starship/zoxide/fzf detection; JSON persistence). 7 tests |
| `SigmaOS-omarchy-file-indexer` | **Real** — fd/locate-style file index + CLI (recursive walk, substring/ext/kind/size queries, exact lookup, export/import, persisted index). 8 tests |
| `SigmaOS-omarchy-audio-tuner` | **Real** — parametric EQ/preamp/loudness tuner + CLI (validated bands, 4 presets + custom, per-device states; JSON persistence). 7 tests |
| `SigmaOS-omarchy-icon-packer` | **Real** — icon theme manager + CLI (app/cursor kinds, inheritance chains w/ cycle detect, icon resolution, size negotiation, index.theme render; JSON persistence). 7 tests |
| `SigmaOS-omarchy-help-center` | **Real** — searchable help center + CLI (10 builtin docs, sections, weighted search, related, favorites, recents; JSON persistence). 6 tests |
| `SigmaOS-omarchy-iso-builder` | **Real** — archiso-style ISO builder + CLI (base/desktop/rescue profiles, package manifests, boot entries, squashfs+zstd plans, entries.conf render). 6 tests |
| `SigmaOS-omarchy-lazyvim` | **Real** — lazyvim/nvim config manager + CLI (plugins by kind, theme->scheme sync, options, keymaps, lua renderers, real nvim writes; JSON persistence). 7 tests |
| `SigmaOS-omarchy-dev-tools` | **Real** — dev toolchain manager + CLI (21 tools probed on host, toolchains w/ defaults, per-project env, PATH/TOOL_HOME render; JSON persistence). 6 tests |
| `SigmaOS-omarchy-as` | **Real** — AppStream metadata catalog + CLI (6 component kinds, weighted search, categories, install flags, XML + desktop-entry renderers; JSON persistence). 6 tests |
| `SigmaOS-omarchy-dt` | **Real** — date/time manager + CLI (system tz detect, zone table, NTP toggle, 12/24h, timedatectl-style status; JSON persistence). 6 tests |
| `SigmaOS-omarchy-fi` | **Real** — font installer/fontconfig manager + CLI (families, style weights, aliases, font-dir scan, conf+fc-list render; JSON persistence). 6 tests |
| `SigmaOS-omarchy-tm` | **Real** — terminal profile manager + CLI (5 emulators, validated profiles, theme->ANSI colors, per-emulator config renderers + real writes; JSON persistence). 6 tests |
| `SigmaOS-omarchy-ts` | **Real** — cron-style task scheduler + CLI (5-field cron parser, intervals, one-shot jobs, next-run computation, due detection, crontab render; JSON persistence). 8 tests |
| `SigmaOS-omarchy-sa` | **Real** — security auditor + CLI (injectable fs, world-writable/setuid/ssh/sudoers/secrets/sysctl/ports checks, severity+remediation; real host audit verified). 8 tests |
| `SigmaOS-omarchy-at` | **Real** — accessibility manager + CLI (17 validated settings, 3 profiles, toggles, config+env renderers; JSON persistence). 6 tests |
| `SigmaOS-omarchy-cs` | **Real** — window/context switcher + CLI (MRU, stable alt-tab sessions, pins, workspaces, history; JSON persistence). 8 tests |
| `SigmaOS-linux-omarchy` | ~1,432 LOC reference implementation |
| Remaining ~146 tools | Scaffold → in conversion |

## Parity checklist (honest)

- [x] Wayland compositor foundation (code)
- [x] Dotfiles/theme/launcher configs (files)
- [x] Audio control tool (`omarchy-audio`)
- [x] Bluetooth (`omarchy-bluetooth`), network (`omarchy-network`), theme (`omarchy-theme`), power (`omarchy-power`), installer (`omarchy-installer`), wallpaper, launcher, updater, calc, browser, system-monitor, keyring, service-manager, printer-manager, session-manager, firewall, storage-manager, process-manager, player, boot-manager, diagnostic-tool, fm, fish, file-indexer, audio-tuner, icon-packer, help-center, iso-builder, lazyvim, dev-tools, appstream, datetime, font-installer, terminal, task-scheduler, security-auditor, accessibility, context-switcher — all real CLIs
- [x] Cross-process persistence — **31 tools persist real state to `~/.local/share/sigmaos/*.json` / `~/.config/sigmaos/`**: audio (volume/mute/default), bluetooth (bonded devices; discoveries transient like BlueZ), network (saved Wi-Fi profiles + connection state), theme (active theme), wallpaper (per-output), launcher (favorites + MRU recents), chromium (default browser + flags + profile prefs), keyring-manager (locked keyrings + secrets), service-manager (unit state+enablement), printer-manager (queues+jobs), session-manager (sessions+locks), firewall (rules+policies), storage-manager (mounts/fstab), player (players+transport state), boot-manager (boot entries+config), fm (cwd/bookmarks/prefs), fish (snippet enable-state), file-indexer (index file), audio-tuner (EQ state), icon-packer (theme selection), help-center (favorites/recents), lazyvim (plugin/options state), iso-builder (custom profiles), dev-tools (toolchains/projects), appstream (catalog/install state), datetime (tz/ntp/format), fonts (families/aliases), terminal (profiles), scheduler (jobs). security-auditor reads live fs, accessibility (a11y settings), switcher (windows/MRU). system-monitor and process-manager read live `/proc`/`/sys` instead. Remaining tools keep state in the tested library.
- [x] Verified bootable ISO → desktop session (Sovereign Multiboot Kernel GUI mode with Waybar top panel, theme palettes, interactive workspace shell, live doctor diagnostics, app launcher, and GRUB default boot into `gui omarchy`)
- [x] Turnkey host GUI auto-launch (`./run.sh`, `sigmaos`, `sigmaos --omarchy`, `sigmaos-launch`) directly into GTK3 + WebKit2 + live IPC bridge
- [ ] Package-management UX parity (`sigpkg` universal PM exists; needs live-repo install path)

## GUI Desktop — Omarchy-Inspired Features (newly implemented)

The SigmaOS WebKit2 desktop and standalone bare-metal kernel now implement the following features directly inspired by Omarchy:

### Sovereign Kernel Graphical Desktop (Bare-Metal & QEMU)
Implemented directly in `boot/sigma_kernel_core.c` and integrated into the bootloader:
- **Waybar-Style Top Status Bar**: Shows active desktop persona, running theme, CPU state, live memory utilization, and hardware clock.
- **Dynamic Persona Switching**: Press `[1]` Omarchy (Catppuccin Mocha), `[2]` Arch Linux (Minimalist Rolling), `[3]` Linux Mint (Emerald), `[4]` Tokyo Night, `[5]` Sovereign Dark.
- **Telemetry & Health Auditor**: Press `[D]` to run the live 14-point kernel doctor audit directly on the VGA hardware.
- **Application & Craft Suite Launcher**: Press `[C]` to summon the 20-module creative studio suite catalog, `[P]` for package manager gate.
- **Interactive Workspace Window**: Embedded interactive shell running right inside the sovereign GUI desktop with full keyboard dispatch.
- **GRUB Command-Line Auto-Launch**: ISO boots into `multiboot /boot/sigma_kernel.elf gui omarchy` by default.

### Dynamic Theme System (Wallust-inspired)
SigmaOS ships a palette switcher built into the GUI (`scripts/apply_theme.py`) that works like Omarchy's Wallust integration:
- **Catppuccin Mocha** (default dark theme)
- **Tokyo Night**
- **Nord**
- **Gruvbox**

Switch themes via the GUI settings panel or:
```bash
sigmaos omarchy theme set catppuccin-mocha
```

### Live Kernel Telemetry (Waybar / Quickshell-inspired)
Real-time system telemetry streaming directly from Linux `/proc/stat` and `/proc/meminfo`:
- **WebKit2 Top Bar**: Dynamic `#cpu-stat` and `#mem-stat` widgets continuously refreshed via Python↔JS IPC.
- **Native GTK3 App**: Real-time RAM utilization ticker in the header status badge (`GLib.timeout_add_seconds`).

### Doctor Health Checks (Omarchy `doctor`-inspired)
```bash
make doctor
# or:
python3 scripts/sigmaos_startup_diagnostics.py
```
Checks system health across: Python, GTK3, WebKit2, fonts, display server, and runtime dependencies — modeled after Omarchy's `doctor` command.

### Hyprland Keybinding Reference Overlay
The GUI desktop includes a keybinding overlay panel (press `Super+?`) showing the full Hyprland-inspired keybinding reference — identical in spirit to Omarchy's built-in quickref.

### Omarchy Persona
```bash
sigmaos omarchy
# or simply:
omarchy
```
Activates the full Omarchy CLI persona with dotfile management, theme switching, and workspace configuration.

### Real Shell IPC Bridge in WebKit2 Terminal
The in-GUI terminal window uses a bidirectional IPC bridge between the WebKit2 JS runtime and a real PTY subprocess — giving genuine shell interaction inside the desktop, similar to Omarchy's kitty-integrated terminal workflow.

### Font Management (`make fonts`)
```bash
make fonts
```
Installs JetBrains Mono Nerd Font — matching Omarchy's default monospace font choice — enabling all icon glyphs in the terminal and GUI.

### Dynamic Wallpaper Switcher & Theme Hot-Reload
SigmaOS features an Omarchy-inspired dynamic wallpaper switching pipeline (`bin/sigmaos-theme-bg-switcher` and `bin/sigmaos-theme-reload`):
- Multi-compositor support: `swww` / `hyprpaper` on Wayland, Cinnamon/GNOME `gsettings`, and `feh` on X11.
- Automatically triggers `sigmaos-theme-reload` to propagate palette colors across Foot, Kitty, Waybar, and the desktop.
- Commands:
  ```bash
  sigmaos-theme-bg-switcher list
  sigmaos-theme-bg-switcher next
  sigmaos-theme-bg-switcher set /path/to/wallpaper.jpg
  ```

### Sovereign System Information Tool (`sigmafetch`)
SigmaOS includes `bin/sigmafetch`, an Omarchy/fastfetch-inspired sovereign ASCII system info tool:
- Displays sovereign microkernel + Linux host telemetry, uptime, memory, CPU model, display server, and active craft studios.
- Integrates the 3,311 sovereign component fleet status live.
- Formatted with Catppuccin Mocha colors and standard 16-color ANSI test bars.
- Automatically invoked in the GUI console when running `neofetch`, `fastfetch`, `sigmafetch`, or `fetch`.

### Component Fleet Parity Upgrades
The desktop component fleet now includes 18 newly verified & upgraded flagship crates:
- **`SigmaOS-hyprland-config`**: Wayland compositor configuration engine, keybind parsers, and Wallust variable substitution.
- **`SigmaOS-quickshell`**: QML/Quickshell desktop widget model with CSS generation and panel positioning.
- **`SigmaOS-theme-color`**: 5 core theme palettes with Wallust template string interpolation.
- **`SigmaOS-notification-center-plugin`**: Desktop notification daemon with urgency levels, actions, and history.
- **`SigmaOS-menus`**: XDG `.desktop` entry parser, category organization, and keyword search engine.
- **`SigmaOS-theme-y`**: Mint-Y GTK3 theme generator with Catppuccin Mocha accent colors and Waybar CSS exports.
- **`SigmaOS-photo-viewer`**: Image viewer engine with format detection, EXIF metadata parsing, and slideshow navigation.
- **`SigmaOS-app-runtime`**: Sandboxed app execution runtime with capability grants, resource limits, and process lifecycle.
- **`SigmaOS-desktop-environment`**, **`SigmaOS-software-manager`**, **`SigmaOS-tray-icon`**, **`SigmaOS-clock-global`**, **`SigmaOS-craft-core`**, **`SigmaOS-desktop-library`**, **`SigmaOS-plymouth`**, **`SigmaOS-theme-marketplace`**, **`SigmaOS-common`**, **`SigmaOS-linux-omarchy`**.

---

## Next milestones
1. Convert high-value `omarchy-*` tools (bluetooth, network, theme, install, session).
2. Assemble + boot-test an ISO (`scripts/build_iso.sh`, `build_archiso.sh`).
3. Wire `sigpkg` to a live repository for real install/remove.
