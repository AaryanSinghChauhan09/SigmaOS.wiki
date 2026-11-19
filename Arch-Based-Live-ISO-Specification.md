# SigmaOS Arch-Based Live ISO Specification

## Overview

SigmaOS delivers a turnkey, reproducible, and installable live operating system image built upon the Arch Linux package ecosystem and ALPM substrate.

---

## Profile Architecture (`iso/archiso/`)

The live image profile is defined in `iso/archiso/` and built via `scripts/build_archiso.sh`.

### Key Configuration Files:
- **`profiledef.sh`**:
  - `iso_name`: `sigmaos-desktop`
  - `iso_label`: `SIGMAOS_YYYYMM`
  - `buildmodes`: `('iso')`
  - `bootmodes`: BIOS syslinux (MBR/El Torito) + UEFI systemd-boot (ia32/x64 El Torito)
  - `airootfs_image_type`: `squashfs` with `zstd` level 19 compression
- **`packages.x86_64`**:
  - **Base Substrate**: `base`, `base-devel`, `linux`, `linux-firmware`, `systemd`, `systemd-sysvcompat`, `btrfs-progs`, `e2fsprogs`, `dosfstools`, `xfsprogs`.
  - **Networking**: `networkmanager`, `wireless_tools`, `wpa_supplicant`, `iwd`, `bluez`, `bluez-utils`, `openssh`, `rsync`.
  - **Wayland & Compositor**: `hyprland`, `waybar`, `wallust`, `foot`, `alacritty`, `kitty`, `rofi-wayland`, `dunst`, `wlogout`, `grim`, `slurp`, `wl-clipboard`, `xdg-desktop-portal-hyprland`.
  - **Audio & Media**: `pipewire`, `pipewire-pulse`, `pipewire-alsa`, `wireplumber`, `pavucontrol`.
  - **Development & Shells**: `rust`, `cargo`, `python`, `git`, `neovim`, `tmux`, `zsh`, `fish`, `starship`.
- **`airootfs/`**:
  - Overlay configuration containing `/usr/local/bin/sigmaos-install`, auto-login Getty service units, default sudoers configuration, and Pacman mirror lists.

---

## Build Procedure

```bash
# Verify profile dependencies and build:
cd /home/aaryansinghchauhan/SigmaOS
bash scripts/build_archiso.sh

# If mkarchiso is present:
# Builds output image in out/sigmaos-desktop.iso
```

---

## Hardware Support & Session Architecture

- **Graphics Drivers**: Autodetects Intel Xe/Iris (i915/xe), AMD Radeon (amdgpu), NVIDIA proprietary/open modules, and VirtIO-GPU.
- **Display Server**: Native Wayland session with XWayland compatibility layer for legacy applications.
- **Audio Stack**: Low-latency PipeWire graph managed by WirePlumber.
- **Desktop Session**: Hyprland dynamic tiling window manager paired with Waybar aesthetic status bar and Wallust wallpaper-driven color harmonizer.
