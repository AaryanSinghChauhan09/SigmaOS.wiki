# SigmaOS Defensive Installer and Storage Safety Architecture

## Overview

The SigmaOS Installer (`iso_root/installer/install.sh` and `/usr/local/bin/sigmaos-install`) adheres to rigorous defensive programming principles to prevent accidental data loss or destruction of host workstations during development and live media testing.

---

## Core Safety Invariants

### 1. Default Non-Destructive Simulation (`DRY_RUN=1`)
By default, executing the installer performs a non-mutating dry run simulation. It displays the planned partition schema, filesystem layout, mount structure, and configuration without issuing any write commands (`sgdisk`, `mkfs.*`, `dd`).

```bash
# Default execution runs safely in dry-run mode:
./iso_root/installer/install.sh /dev/vda

# Explicit dry-run verification:
./iso_root/installer/install.sh --auto --dry-run /dev/vda
```

### 2. Multi-Parameter Destructive Authentication
To perform an actual, destructive installation, the installer strictly requires both authentication flags to prevent accidental command dispatch:
- `--destructive`
- `--confirm-disk <TARGET_DEV>`

```bash
# Destructive execution requires dual verification flags:
sudo ./iso_root/installer/install.sh --auto --destructive --confirm-disk /dev/vda /dev/vda
```

### 3. Active Host Root Drive Guard
The installer dynamically interrogates the host operating system to identify the partition and physical storage device mounting `/`:
```bash
ACTIVE_ROOT_SRC="$(findmnt -no SOURCE /)"
ACTIVE_ROOT_DISK="$(lsblk -no PKNAME "$ACTIVE_ROOT_SRC")"
```
If the user specifies a block device that matches the active system drive, the installer halts immediately with a fatal exit code, prohibiting accidental overwrites of the host operating system.

### 4. Active Partition Mount Safety Probe
Before any partition operations take place, `/proc/mounts` is scanned. If any partition on the target device is actively mounted by the kernel, the operation is blocked until explicitly unmounted.

### 5. Signal Traps & Resource Cleanup
An industrial exit trap handles `SIGINT` (Ctrl+C), `SIGTERM`, and normal script termination (`EXIT`):
- Unmounts any target chroot filesystems (`/mnt/sigmaos/boot`, `/mnt/sigmaos`) in reverse hierarchical order.
- Releases the global installer lockfile (`/tmp/sigma_install.lock`).
- Flushes detailed diagnostic execution trails to `/tmp/sigma_install.log`.

### 6. LUKS2 Full Disk Encryption & Interactive TUI
The guided terminal installer (`sigmaos-installer-tui` or `omarchy install`) supports optional LUKS2 container encryption:
- Sets up an encrypted container on the root partition with AES-XTS-PLAIN64 cipher.
- Mounts and formats Btrfs subvolumes (`@` and `@home`) inside the mapper device `/dev/mapper/cryptroot`.
- Prompts for a secure passphrase during installation and configures `crypttab` and initramfs hooks automatically.

---

## Safe Virtual Machine Testing (QEMU)

Installation must always be tested within an isolated virtual disk rather than host hardware:

```bash
# 1. Create a disposable virtual test disk
qemu-img create -f qcow2 /tmp/sigmaos_test.qcow2 32G

# 2. Boot ISO with the virtual disk attached
qemu-system-x86_64 \
  -m 4096 \
  -enable-kvm \
  -drive file=/tmp/sigmaos_test.qcow2,format=qcow2,if=virtio \
  -cdrom out/sigmaos-desktop.iso \
  -boot d

# 3. Inside the live ISO environment, verify simulation first:
sigmaos-install --dry-run /dev/vda

# 4. Perform installation to the virtual disk:
sigmaos-install --destructive --confirm-disk /dev/vda /dev/vda
```
