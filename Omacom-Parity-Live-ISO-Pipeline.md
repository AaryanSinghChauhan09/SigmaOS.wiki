# SigmaOS / Omarchy Live ISO Build Pipeline (`omacom/omarchy-iso` Parity)

## 1. Overview
The SigmaOS Live ISO build pipeline utilizes an enhanced `archiso` profile definition configured for out-of-the-box Wayland hardware acceleration, sovereign microkernel drivers, and pre-packaged Omarchy desktop dotfiles.

## 2. Directory Layout (`iso/archiso/`)
- `profiledef.sh`: Defines ISO image parameters, squashfs zstd compression level 19, boot modes (BIOS + UEFI IA32/X64), and file permissions.
- `packages.x86_64`: Curated list of 55 essential packages encompassing Hyprland, Waybar, Wallust, Foot, Alacritty, Kitty, Starship, Neovim, and audio/graphics drivers.
- `airootfs/`: Root overlay containing `/etc/os-release` and welcome banner in `/etc/motd`.

## 3. Orchestration Script
Run [`scripts/build_iso.sh`](file:///home/aaryansinghchauhan/SigmaOS/scripts/build_iso.sh):
```bash
./scripts/build_iso.sh          # Validate profile definitions
sudo ./scripts/build_iso.sh --build  # Build bootable ISO
```
