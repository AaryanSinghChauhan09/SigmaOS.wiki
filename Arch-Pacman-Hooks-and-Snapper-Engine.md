# Arch ALPM Hooks & Snapper Btrfs Rollback Engine

## Overview
SigmaOS features automated rollback protection and package lifecycle hooks (`arch_pacman_hooks_snapper_v35.rs`). Inspired by Arch Linux's `libalpm` transaction hooks and openSUSE/Omarchy's Snapper Btrfs snapshots, this subsystem ensures that system updates can be rolled back with zero data loss.

## Features & Implementation

### 1. ALPM Transaction Hooks (`.hook`)
Declarative Pacman hook generation:
- **PreTransaction Hook**: Triggers before package installation, removal, or rolling upgrade (`-Syu`), taking a baseline snapshot of root (`@`).
- **PostTransaction Hook**: Automatically calculates delta changes and pairs post-update snapshots to the pre-update identifier.

### 2. Snapper Snapshot Pair Management
- **Pre/Post Association**:
  ```bash
  snapper -c root create -t post --pre-number 101 -d "pacman -Syu complete" -c number
  ```
- **Instant Rollback**:
  ```bash
  snapper -c root rollback 101
  ```
- **Cleanup Policies**: Configurable `number` and `timeline` retention algorithms to prevent storage exhaustion on Btrfs pools.

## Verification
- **Unit Testing**: 4 passing AAA tests under Rust 2021.
- **Safety**: Safe Rust code only (`#![forbid(unsafe_code)]`).
