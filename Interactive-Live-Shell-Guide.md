# SigmaOS Live Interactive Shell Guide

## Overview
To allow you to experience SigmaOS directly in your terminal just like an installed Arch or Omarchy system without leaving your current host, SigmaOS includes an **Interactive Live OS Shell** (`sigmaos-interactive`).

## Launching the Interactive Environment
Run in your terminal:
```bash
sigmaos-interactive
```
This drops you into an interactive session with the SigmaOS prompt:
```
sigmaos:~$
```

## Available Commands Inside the Session
- **Arch Pacman & ALPM Updates**:
  ```bash
  pacman -Syu
  pacman -S neovim
  ```
- **Arch User Repository (AUR)**:
  ```bash
  sigpkg aur hyprland
  ```
- **Omarchy Desktop Controls**:
  ```bash
  omarchy doctor
  omarchy theme list
  omarchy theme set catppuccin-mocha
  ```
- **System Information & Status**:
  ```bash
  sigmaos --status
  ```
- **Exit Session**:
  ```bash
  exit
  ```
