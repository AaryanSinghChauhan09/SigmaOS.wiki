# SigmaOS-nvidia-settings

> **Status:** Implemented locally on `main` (`3/3` AAA integration tests passing; `cargo fmt`, `cargo clippy -- -D warnings` clean; GitHub repo creation pending `createRepository` rate-limit cooldown) | **Language:** Rust (`#![forbid(unsafe_code)]`) | **License:** `GPL-3.0-or-later`

`SigmaOS-nvidia-settings` (`sigmaos-nvidia-settings`) is the SigmaOS GPU driver configuration, PRIME offload & power/thermal profile manager.

## Implemented Subcommands & Library API (`sigmaos_nvidia_settings_lib`)

- `telemetry --card <sysfs_dir>` — Reads PCI vendor ID, power cap (mW), and GPU temperature (mC) from DRM/hwmon sysfs (`..` traversal rejected).
- `set --prime <integrated|on-demand|performance> [--power <adaptive|maximum|auto>] [--fan <0..100>] [--out <path>]` — Generates PRIME render-offload env (`__NV_PRIME_RENDER_OFFLOAD`, `__GLX_VENDOR_LIBRARY_NAME`, `__VK_LAYER_NV_optimus`), PowerMizer mode, and fan target configs with `--dry-run` default, `--apply`, and `--json`.

## Verification

- `cargo fmt --check` — passing
- `cargo clippy --offline --all-targets -- -D warnings` — passing
- `cargo test --offline` — `3/3` AAA integration tests passing
