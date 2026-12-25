# SigmaOS-kernel-debian

> **Status:** Implemented & Published (`7/7` tests passing; `cargo fmt`, `cargo clippy -- -D warnings` clean) | **Language:** Rust | **License:** `GPL-3.0-or-later`

`SigmaOS-kernel-debian` (`sigmaos-kernel-debian`) is the Debian `trixie` kernel meta-component for SigmaOS, covering `linux-image-amd64` / `linux-headers-amd64` / `initramfs-tools` package planning, storage/filesystem initramfs module lists (`nvme`, `ahci`, `virtio_blk`, `btrfs`, `ext4`, etc.), and `ro` kernel cmdline + lockdown parameter validation.

## Verification

- `cargo fmt --check` — passing
- `cargo clippy --offline --all-targets -- -D warnings` — passing
- `cargo test --offline` — `7/7` tests passing (`6` unit + `1` CLI integration test)
