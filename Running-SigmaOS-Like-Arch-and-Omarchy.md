# How to Run & Experience SigmaOS (Just Like Arch & Omarchy)

## Overview
SigmaOS gives you three different execution modes depending on how you want to run it:
1. **Direct Terminal & CLI Mode**: Run `sigmaos` or `omarchy` directly from your terminal.
2. **Graphical Workstation & Desktop Mode**: Run the native Wayland/GUI persona.
3. **Bootable Virtual Machine / ISO Mode**: Boot the actual ISO in QEMU.

---

## 1. Quick Global Commands (Available Anywhere)

SigmaOS is linked directly to `~/.local/bin/sigmaos` and `~/.local/bin/omarchy`.

### Run the Arch Linux Persona
```bash
sigmaos arch
```
*Gives you minimal rolling release access, `pacman` and `aur` commands, makepkg build flow, and clean TTY integration.*

### Run the Omarchy Aesthetic Persona
```bash
sigmaos omarchy
# or simply
omarchy
```
*Activates the Hyprland dynamic tiling profile, Wallust wallpaper theme engine, Waybar status bar, and Kitty/Starship terminal configs.*

### Run System Health Doctor
```bash
omarchy doctor
# or
sigmaos --check
```

---

## 2. Launching the Graphical Desktop Environment

To launch the full graphical SigmaOS Workstation GUI with window management, Craft creative suite, and system controls:
```bash
cd ~/SigmaOS
./run.sh --gui
```
Or simply:
```bash
./run.sh
```

---

## 3. Running as a Real Bootable OS in QEMU

If you want to boot the actual operating system image as a virtual machine (just like booting an Arch Linux or Omarchy Live USB ISO):
```bash
cd ~/SigmaOS
./run.sh --qemu
```
*This boots `/home/aaryansinghchauhan/SigmaOS/build/sigmaos-desktop-preview.iso` directly using QEMU x86_64 with Limine/GRUB bootloader, kernel handoff, and installer wizard.*

---

## 4. Package Management Syntax (Pacman & AUR)

SigmaOS translates native Arch commands through `sigpkg`:
```bash
# Update the system (rolling upgrade)
pacman -Syu

# Install packages
pacman -S hyprland waybar kitty

# Query Arch User Repository
sigpkg aur neovim
```
