# Experiencing the SigmaOS Desktop & Live Personas

## Why You Don't Need to Replace Your Host Linux Mint to Run SigmaOS
Your host system is currently running **Linux Mint (Cinnamon X11)**. Rather than requiring you to wipe your machine or replace your active display server, SigmaOS provides nested, containerized, and standalone graphical session runners that let you experience SigmaOS just like Arch or Omarchy on top of your existing display.

---

## 1. Launching the Omarchy Desktop Experience
Run:
```bash
~/SigmaOS/scripts/launch_omarchy_nested_session.sh
```
- If you have `Xephyr` installed (present on your system at `/usr/bin/Xephyr`), it opens a nested isolated display window running the full visual desktop environment with Wallust themes and window management.
- If running under native Wayland, it connects directly to the hardware DRM compositor.

---

## 2. Interactive Terminal Personas
Open a terminal and run:
```bash
# Arch Linux Persona
sigmaos arch

# Omarchy Linux Persona
sigmaos omarchy

# Omarchy Health Diagnostics
omarchy doctor
```

---

## 3. Running as a Real Bare-Metal or VM Operating System
To boot SigmaOS as a complete standalone operating system independent of your host:
```bash
cd ~/SigmaOS
./run.sh --qemu
```
Or build the bootable Live USB image:
```bash
cd ~/SigmaOS
sudo ./scripts/build_archiso.sh
```
