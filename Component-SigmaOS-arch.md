# SigmaOS-arch

This page documents the `SigmaOS-arch` component in the SigmaOS ecosystem.

## Repository

- [https://github.com/AaryanSinghChauhan09/SigmaOS-arch](https://github.com/AaryanSinghChauhan09/SigmaOS-arch)

## Description

The Arch Linux Persona CLI and integration gateway for SigmaOS. Exposes the `arch` command-line executable, bridging userland commands with the underlying ALPM engine and Arch User Repository (AUR).

## Features

- **Persona Lifecycle & Status:** Real-time health reporting for the Arch Linux Minimalist persona.
- **Pacman Pass-through:** Delegates `-S`, `-Syu`, `-Ss`, `-Si`, `-Rns`, `-Q` operations directly to the ALPM engine.
- **Arch User Repository Bridge:** Live search and metadata retrieval via AUR v5 RPC.
- **Substrate Diagnostics:** Health verification of Arch mirrors, `/etc/pacman.conf`, and `mkinitcpio` hooks.

## CLI Usage (`arch`)

```bash
# Check persona status
arch status

# Pacman operations
arch pacman -Syu
arch pacman -Ss neovim

# Search the Arch User Repository
arch aur hyprland

# Substrate health check
arch doctor
```

## Architecture & Verification

- **Language:** Rust
- **Tests:** 5 unit and integration tests passing with 0 warnings.
- **Branch:** `main` (single branch per repository, 0 open PRs).
