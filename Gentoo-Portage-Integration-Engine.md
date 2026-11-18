# Gentoo Portage Engine & USE-Flag Optimization Integration

## Overview
SigmaOS incorporates Gentoo Linux's source-level flexibility and compilation optimization framework via the `SigmaOS-linux-gentoo` subsystem. This subsystem enables fine-grained target-hardware optimization, selective dependency compilation via USE flags, and automated ebuild dependency tree resolution.

## Features & Implementation

### 1. Portage Profile & make.conf Generation
The system dynamically configures compiler flags (`CFLAGS`, `CXXFLAGS`, `MAKEOPTS`) and global USE-flag states:
- **Default Profile**: `-O2 -march=x86-64-v3 -pipe` targeting modern 64-bit microarchitectures.
- **Modern Defaults**: Enabled `wayland`, `pipewire`, `vulkan`, `systemd`, with legacy X11/KDE flags disabled by default for slim userspace binaries.

### 2. USE Flag Conditional Dependency Resolution
Ebuild definitions in SigmaOS evaluate conditional dependencies at build time:
```rust
let active_deps = ebuild.resolve_dependencies(&portage_config);
```
- Supports positive flag conditions (`wayland? ( dev-libs/wayland )`)
- Supports negated flag conditions (`!systemd? ( sys-auth/elogind )`)

### 3. Emerge Action Orchestration
The subsystem automates atomic package builds with complete flags:
- `--update --deep --newuse` synchronization
- Safe sandboxed builds with userland privilege dropping

## Verification & Test Results
- **Unit Testing**: 7 passing tests adhering to Arrange-Act-Assert (AAA) standards.
- **Rust Safety**: Strict `#![forbid(unsafe_code)]` with zero compiler warnings.
