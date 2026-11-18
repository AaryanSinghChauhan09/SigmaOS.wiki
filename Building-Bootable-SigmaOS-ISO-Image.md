# Building and Booting the Standalone SigmaOS ISO

## Overview
SigmaOS features a reproducible ISO generation profile based on `archiso` (the official Arch Linux live ISO build system) combined with Omarchy's Wayland Hyprland desktop environment, Wallust color theming, and Btrfs snapshot capabilities.

## Architecture & ISO Profile Structure
Located at [`/home/aaryansinghchauhan/SigmaOS/iso/archiso`](file:///home/aaryansinghchauhan/SigmaOS/iso/archiso):
- `profiledef.sh`: Defines ISO metadata, filesystem labels (`SIGMAOS_ARCH_202611`), and boot modes (UEFI x86_64 + BIOS El Torito).
- `packages.x86_64`: Curated package manifest including Linux kernel, Btrfs tools, NetworkManager, Hyprland, Waybar, Wallust, PipeWire, and Starship shell.
- `airootfs`: Root overlay containing pre-configured default users, desktop autostarts, and systemd units.
- `efiboot` / `grub` / `syslinux`: Multi-target bootloader entries for UEFI Secure Boot and legacy BIOS machines.

## How to Build the ISO on Arch Linux / Arch-Based Systems
Install `archiso`:
```bash
sudo pacman -S archiso
```
Run the automated build script:
```bash
cd ~/SigmaOS
sudo ./scripts/build_archiso.sh
```
The resulting bootable image (`sigmaos-x86_64.iso`) is placed in `~/SigmaOS/out/`.

## Flashing to a USB Drive
```bash
sudo dd bs=4M if=out/sigmaos-x86_64.iso of=/dev/sdX status=progress oflag=sync
```
*(Replace `/dev/sdX` with your USB drive identifier).*

## Booting in a Virtual Machine (QEMU)
```bash
qemu-system-x86_64 \
    -enable-kvm \
    -m 4096 \
    -smp 4 \
    -cpu host \
    -vga virtio \
    -cdrom out/sigmaos-x86_64.iso \
    -boot d
```
