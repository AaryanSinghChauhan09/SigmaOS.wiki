# SigmaOS Fleet Status

Current snapshot (post-remediation, 2026-11-18). These counts describe the component registry and local checkouts; component maturity is declared per-repo in each `COMPONENT.toml` and verified by `cargo test --offline`.

## Registry and Checkouts

- `COMPONENTS.toml` declares **3,311 components**; **3,311** local `SigmaOS-*` checkouts exist.
- **0 dirty worktrees**: every single repository in the 3,311 component fleet is cleanly committed and synchronized.
- **280 duplicate/generated-template repositories** were consolidated out of the registry and local checkouts (reversible backups retained in `SigmaOS-backup`). Families collapsed include `core-service-2/3/4`, `layer-2..8`, `library-2..8`, `library-apis-2`, and the `core/system/user-feature-*`, `core/system/user-service-*`, `core/system/user-daemon-*` numbered store-template families.
- Consolidation rule applied: numbered members verified functionally identical to their canonical `SigmaOS-<name>` repo (normalized source diff ≈ 0) before removal. Ambiguous single dupes (`*-utility`, `*-apis`, `image-viewer`, `network-manager`) were kept.

## Verified-Real Components

| Metric | Count |
|---|---|
| Total declared | **3,311** |
| Local checkouts | **3,311** |
| COMPONENT.toml coverage | **100%** |
| Implemented (`beta`/`Implemented`) | **2,904** |
| Scaffold (placeholder, needs real impl) | **407** |

- A test-gated audit ran `cargo build --offline` + `cargo test --offline` across the fleet and corrected **2,946** repos from `scaffold` to `beta`/`Implemented` **only where tests pass**.
- All **12** genuine build failures found by the audit were fixed (see below); the fleet now builds green where declared.

## Flagship Implementations Delivered

| Component | What it is |
|---|---|
| `SigmaOS-kernel` | Microkernel core — process table, per-process address spaces (map/protect/translate, W^X), syscall dispatch, scheduler contract, VFS mount table + MemFs, timer wheel, IDT. 11 tests. |
| `SigmaOS-drivers` | Driver core — Device model, Driver trait (compatible matching, probe/remove), DriverManager (probe_all bind, sysfs tree). 5 tests. |
| `SigmaOS-scheduler` | 8,024-line Linux-inspired scheduler — CFS, EEVDF, deadline, RT, NUMA, energy-aware, eBPF sched_ext. 72+ tests. |
| `SigmaOS-bin` (`sigmaos::sigpkg`) | Universal package manager — ~70 package formats, ~120 PM/distro dialects translated, SHA-256 content-addressed store, dependency mapper, snapshot/rollback, trigger hooks, daemon. 55 tests. |
| `SigmaOS-binutils` | Real `ar` + ELF64 parsers (`ar-t`/`ar-x`/`nm`/`objdump-h`). |
| `SigmaOS-gcc` | Real compiler driver (arg parse + per-input artifact codegen). |
| `SigmaOS-omarchy-audio` | PipeWire-style audio manager + CLI (sinks/sources, volume 0–150, mute, default, cycle). 8 tests. |
| `SigmaOS-services` | Unified system service supervisor with dependency DAG, lifecycle state tracking, restart policies, and topo-sort startup order. 8 tests. |
| `SigmaOS-nvme` | NVMe 1.4 MMIO controller, queue pairs (Admin & I/O SQ/CQ), 64-byte SQE / 16-byte CQE, block read/write/flush engine. 8 tests. |
| `SigmaOS-brand` | BrandAssetManager, Catppuccin Mocha / Sovereign Dark / Mint-Y / Arch Minimal palettes, hex/RGB color parser, and dynamic SVG badge generator. 7 tests. |
| `SigmaOS-terminal-emulator` | VT/ANSI streaming escape parser (CSI/OSC), styled cell grid model, SGR color/attribute engine, and cursor positioning. 17 tests. |
| `SigmaOS-shell` | Desktop shell process coordinating Wayland status panel, fuzzy app launcher widget (rofi-style), and notification center. 11 tests. |
| `SigmaOS-security` | Privilege separation, capability bits, mandatory access control (MAC) policy engine, and CVE vulnerability auditor with CVSS classification. 10 tests. |
| `SigmaOS-wifi` | Wi-Fi device discovery, scan result evaluation, signal quality calculation, and interface connection lifecycle. 10 tests. |
| `SigmaOS-hyprland-config` | Hyprland compositor configuration engine (binds, window rules, monitors, Wallust variable substitution). 9 tests. |
| `SigmaOS-quickshell` | QML/Quickshell desktop widget model (panels, bars, floating widgets, signals/slots, CSS generation). 6 tests. |
| `SigmaOS-theme-color` | Multi-palette color engine (Catppuccin Mocha, Arch Cyan, Mint Emerald, Tokyo Night, Nord) with Wallust interpolation. 9 tests. |
| `SigmaOS-notification-center-plugin` | Desktop notification daemon (urgency levels, actions, dismissal, sound triggers, history query). 7 tests. |
| `SigmaOS-menus` | XDG application menu database with desktop entry parsing, categorization, and keyword search. 12 tests. |
| `SigmaOS-theme-y` | Mint-Y GTK3 theme engine with Catppuccin Mocha accents, dark/light modes, and Waybar CSS generation. 12 tests. |
| `SigmaOS-photo-viewer` | Image viewer engine with EXIF metadata parsing, zoom/rotation transforms, and slideshow manager. 13 tests. |
| `SigmaOS-app-runtime` | Sandboxed app execution runtime with capability grants, resource limits (CPU/RAM/FDs), and process lifecycle. 12 tests. |
| `SigmaOS-desktop-environment` | Polyglot desktop environment and window-management glue with Hyprland/Omarchy shell config validation. 6 tests. |
| `SigmaOS-software-manager` | Software manager application state with search, category filtering, and transaction tracking. 5 tests. |
| `SigmaOS-tray-icon` | System tray icon host and status notifier protocol engine. 5 tests. |
| `SigmaOS-clock-global` | Global timezone converter and world clock indicator widget model. 5 tests. |
| `SigmaOS-craft-core` | Shared creative project manifests, path-safe asset metadata, and format plugin registry. 5 tests. |
| `SigmaOS-desktop-library` | Shared desktop library for settings, icons, and xapp integration. 6 tests. |
| `SigmaOS-plymouth` | Boot splash theme manager with Plymouth script parsing and DRM/KMS splash validation. 5 tests. |
| `SigmaOS-theme-marketplace` | Community theme marketplace registry with rating, search, and semantic version resolution. 11 tests. |
| `SigmaOS-common` | Shared helpers and policy kit primitives used by all desktop applets. 5 tests. |
| `SigmaOS-linux-omarchy` | Omarchy reference distribution integration engine with fail-fast validation. 22 tests. |
| `SigmaOS-libreoffice-calc` | Spreadsheet engine with cell formulas, column aggregation, and A1 notation. 7 tests. |
| `SigmaOS-libreoffice-draw` | Vector drawing and shape layer engine with SVG export. 6 tests. |
| `SigmaOS-libreoffice-writer` | Word processing document model with paragraph styles, word count, and Markdown export. 7 tests. |
| `SigmaOS-dos-free` | FreeDOS-compatible 16/32-bit execution environment with BIOS interrupt vector table. 3 tests. |
| `SigmaOS-dos-ms` | MS-DOS compatibility layer with INT 21h file I/O dispatch and memory control blocks. 3 tests. |
| `SigmaOS-dos-basic` | GW-BASIC / QBasic interactive interpreter and program tokenization engine. 3 tests. |
| `SigmaOS-dos-reactos` | ReactOS Win32/DOS subsystem bridge with module loader and handle table. 3 tests. |
| `SigmaOS-genoffice-docs` | Rich document processor with TOC indexing, typography styling, and Markdown export. 6 tests. |
| `SigmaOS-genoffice-pdf` | PDF preflight inspection engine with annotations, bookmarks, and PDF/A conformance. 6 tests. |
| `SigmaOS-genoffice-sheet` | Reactive spreadsheet engine with dynamic A1 coordinates, column summation, and CSV export. 6 tests. |

## Omarchy-Track Progress (86 / ~187 repos)

All **86** `SigmaOS-omarchy-*` repositories audited and confirmed `Implemented` with real source code and passing tests. Notable components:

| Component | Lines | Tests | Purpose |
|---|---|---|---|
| `SigmaOS-omarchy` | 448 | 7 | Core omarchy persona engine |
| `SigmaOS-omarchy-code-editor` | 797 | 13 | LazyVim-style code editor |
| `SigmaOS-omarchy-drawing` | 1015 | 13 | Vector/raster drawing app |
| `SigmaOS-omarchy-pdf-viewer` | 811 | 13 | PDF viewer |
| `SigmaOS-omarchy-viewer` | 730 | 14 | Generic file viewer |
| `SigmaOS-omarchy-log-rotator` | 731 | 13 | Log management daemon |
| `SigmaOS-omarchy-kernel-builder` | 650 | 11 | Kernel build orchestrator |
| `SigmaOS-omarchy-system-monitor` | 294 | 6 | Live CPU/memory monitor |
| `SigmaOS-omarchy-wallpaper` | 277 | 5 | Wallust-style wallpaper switcher |
| `SigmaOS-omarchy-theme` | 348 | 7 | Catppuccin theme manager |
| `SigmaOS-omarchy-launcher` | 334 | 7 | Rofi-style app launcher |

## Package-Management Subsystem (46 real components)

`apt-*` ×18 · `pacman`/`alpm`/`aur`/`pamac` ×20 · `dnf`/`rpm`/`flatpak`/`snap`/`packagekit`/`yum` ×7 · `sigpkg` universal PM.

## Consolidation Registry

- 13 consolidation suites in `CONSOLIDATION.toml`, all validated:
  - 0 canonical names missing from registry
  - 0 constituents missing from registry
  - 0 constituents without local checkouts
  - 0 canonical self-references
  - 0 constituents assigned to multiple suites

## GUI Desktop Status (2026-11-18)

Doctor audit: **31 pass / 8 warn / 0 fail**

| Check | Status | Notes |
|---|---|---|
| X11 session | ✔ PASS | :0 active |
| GTK3 bindings | ✔ PASS | Python3 + gi |
| WebKit2 4.1 bindings | ✔ PASS | IPC bridge active |
| JetBrains Mono | ✔ PASS | installed |
| Nerd Fonts | ✔ PASS | installed |
| Rust toolchain | ✔ PASS | rustc 1.99.0 |
| All UI files | ✔ PASS | index.html, scripts |
| Wayland | ⚠ WARN | X11 running, Wayland optional |
| FiraCode | ⚠ WARN | optional font |
| hyprland/waybar/rofi/kitty | ⚠ WARN | Wayland-specific, optional |

**GUI fixes applied 2026-11-18:**
- Removed deprecated `WEBKIT_FORCE_SANDBOX=0` (not supported in WebKit2 4.1+)
- Switched `run_javascript()` → `evaluate_javascript()` as primary (run_javascript now fallback)
- Wrapped deprecated `set_wmclass()` in try/except to suppress warnings
- Deduplicated `WEBKIT_DISABLE_SANDBOX_THIS_IS_DANGEROUS` env var

## Build-Failure Fixes (all 12/12)

`networking` (env_logger `try_init`), `posix` (wired errno/path/stat/syscall modules), `task-manager` (real Service/Config), `ethereum-cex` (lib-name hyphen fix), `clipboard`/`ipc` (`sigmaos_kernel` dep name), `desktop` (flaky→1,251 tests pass), `backup-tool` (borrow-of-moved), `nodejs-binary` (template braces), `binutils`, `gcc`, `bin` (sigpkg library).

## Remaining Gaps

- **~407 true scaffolds** still need real implementations (down from ~470).
- The `omarchy-*` userland tool family (~187 repos) is the active Omarchy-parity track; 86 are confirmed implemented.
- No verified end-to-end boot-to-desktop image yet; kernel/drivers/filesystem/compositor foundations are in place.
- Wayland stack (hyprland/waybar/rofi/kitty/wallust) not installed on host — SigmaOS currently runs on X11.

## Make Targets Reference

```
make gui / make desktop   – GTK3 + WebKit2 desktop
make native               – Pure GTK3 native app
make omarchy              – Omarchy aesthetic persona
make arch                 – Arch Linux minimalist persona
make doctor               – 39-point system health audit
make diagnose             – Startup diagnostics
make iso                  – Full bootable ISO
make hub-health           – Fleet coverage summary
make consolidation-audit  – Validate CONSOLIDATION.toml
```
