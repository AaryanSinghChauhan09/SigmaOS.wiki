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
- **`packages.x86_64`**: 100 packages across core subsystem groups:
  - **Base Substrate**: `base`, `base-devel`, `linux`, `linux-firmware`, `linux-headers`, `systemd`, `systemd-sysvcompat`, `sudo`, `which`, `man-db`, `man-pages`, `bash-completion`.
  - **Storage & Filesystems**: `btrfs-progs`, `e2fsprogs`, `dosfstools`, `xfsprogs`, `ntfs-3g`, `parted`, `smartmontools`.
  - **Networking**: `networkmanager`, `network-manager-applet`, `nm-connection-editor`, `wireless_tools`, `wpa_supplicant`, `iwd`, `bluez`, `bluez-utils`, `openssh`, `rsync`.
  - **Wayland & Compositor Stack**: `hyprland`, `hypridle`, `hyprlock`, `hyprpaper`, `swaybg`, `waybar`, `wallust`, `foot`, `alacritty`, `kitty`, `rofi-wayland`, `mako`, `dunst`, `wlogout`, `grim`, `slurp`, `swappy`, `wl-clipboard`, `cliphist`, `xdg-desktop-portal-hyprland`, `xdg-desktop-portal-gtk`, `polkit-gnome`, `brightnessctl`, `playerctl`.
  - **Audio & Media**: `pipewire`, `pipewire-pulse`, `pipewire-alsa`, `pipewire-jack`, `wireplumber`, `pavucontrol`, `mpv`, `imv`.
  - **Fonts & Typography**: `ttf-jetbrains-mono`, `ttf-jetbrains-mono-nerd`, `noto-fonts`, `noto-fonts-cjk`, `noto-fonts-emoji`, `ttf-font-awesome`.
  - **File Manager & Archives**: `thunar`, `thunar-volman`, `thunar-archive-plugin`, `file-roller`, `p7zip`, `unzip`, `zip`, `tar`, `gzip`, `bzip2`, `xz`, `zstd`.
  - **System Monitoring & CLI**: `btop`, `htop`, `fastfetch`, `tree`, `fzf`, `ripgrep`, `fd`, `bat`, `jq`.
  - **Development & Shells**: `bash`, `zsh`, `fish`, `starship`, `neovim`, `rust`, `cargo`, `python`, `python-pip`.
- **`airootfs/`**:
  - Overlay configuration containing `/usr/local/bin/sigmaos-install`, auto-login Getty service units, default sudoers configuration, and Pacman mirror lists.

---

## Build Procedure

```bash
cd /home/aaryansinghchauhan/SigmaOS

# 1. Profile Validation (works on any host)
bash scripts/build_archiso.sh --validate-only

# 2. Docker Containerized Build (works on any Linux distribution)
bash scripts/build_archiso.sh --docker

# 3. Native Arch Build (requires Arch Linux with mkarchiso)
sudo bash scripts/build_archiso.sh --native
```

---

## Hardware Support & Session Architecture

- **Graphics Drivers**: Autodetects Intel Xe/Iris (i915/xe), AMD Radeon (amdgpu), NVIDIA proprietary/open modules, and VirtIO-GPU.
- **Display Server**: Native Wayland session with XWayland compatibility layer for legacy applications.
- **Audio Stack**: Low-latency PipeWire graph managed by WirePlumber.
- **Desktop Session**: Hyprland dynamic tiling window manager paired with Waybar aesthetic status bar and Wallust wallpaper-driven color harmonizer.
