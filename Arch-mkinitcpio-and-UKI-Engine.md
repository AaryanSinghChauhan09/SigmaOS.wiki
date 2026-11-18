# Arch mkinitcpio & Unified Kernel Image (UKI) Engine

## Overview
SigmaOS incorporates a modern initramfs generation and Unified Kernel Image (UKI) engine (`arch_mkinitcpio_v35.rs`). This integrates modern Arch Linux kernel packaging paradigms with Omarchy's secure boot and instantaneous kernel loading mechanics.

## Architecture & Features

### 1. Compression Optimization
Supports ultra-fast multi-threaded decompression options:
- **Zstandard (`zstd -T0 -19`)**: High-compression default for rapid RAM unpacking during early boot.
- **LZ4 (`lz4 -9`)**: Microsecond-latency uncompressed alternative for embedded or fast-boot virtualization.
- **XZ & Gzip**: Full backwards-compatibility profiles.

### 2. Early-Boot Hook Resolution
Default Omarchy V35 hook pipeline:
`base udev autodetect modconf kms keyboard keymap btrfs filesystems fsck`
- Enables early KMS (Kernel Mode Setting) for flicker-free graphical boot directly into Wayland / Hyprland.
- Initializes Btrfs root filesystem detection before userspace handoff.

### 3. Unified Kernel Image (UKI) Generation
Integrates `systemd-ukify` and direct PE assembly:
- Combines `vmlinuz-linux`, `initramfs-linux.img`, and embedded kernel cmdline (`root=LABEL=SIGMAOS rw quiet splash`) into a single signable UEFI executable: `/boot/EFI/Linux/sigmaos-<version>.efi`.
- Compatible with UEFI Secure Boot without intermediate shim vulnerabilities.

## Verification
- **Unit Tests**: 5 passing AAA tests under Rust 2021.
- **Compile Verification**: Integrated and passing within `SigmaOS/src/distro`.
