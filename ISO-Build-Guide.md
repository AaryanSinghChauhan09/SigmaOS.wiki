# ISO Build Guide

> **Repository move (2026-11-20):** the ISO build pipeline now lives in the
> **[SigmaOS-ISO](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO)**
> component repository — `iso/archiso/`, `scripts/build_archiso.sh`,
> `scripts/ci/qemu_iso_boot.sh`, and the `build-iso.yml`/`boot-smoke.yml`
> workflows all moved there as part of connector-repo modularization.
> Clone SigmaOS-ISO (or work in the fleet sibling `../SigmaOS-ISO`) and run
> the same commands below; new CI builds and releases publish under
> **SigmaOS-ISO releases**, not SigmaOS releases.


This guide explains how to build the SigmaOS live ISO image.

## Quick Start

### Option 1: GitHub Actions (Recommended)

The ISO is built automatically on push to `main`:
1. Push changes to SigmaOS repository
2. The `Build SigmaOS ISO` workflow builds the image in Docker, frees runner
   disk, and **auto-publishes a dated GitHub Release** with the ISO split
   into `<2 GiB` `.part` files + SHA-256 checksums (releases are immutable,
   so each build gets a unique tag).
3. Also uploaded as a 7-day Actions artifact for quick access.

Watch runs: https://github.com/AaryanSinghChauhan09/SigmaOS/actions

### Option 2: Docker (Any Linux Host)

```bash
# Install Docker
sudo apt-get install -y docker.io
sudo systemctl start docker
sudo usermod -aG docker $USER
# Log out and back in

# Build ISO
cd SigmaOS
scripts/build_archiso.sh --docker
```

### Option 3: Native Arch Linux

```bash
sudo pacman -S archiso
sudo scripts/build_archiso.sh --native
```

## Architecture

The ISO uses:
- **Stock Arch Linux kernel** (linux, linux-firmware, linux-headers)
- **Hyprland** Wayland tiling compositor
- **Waybar** status bar
- **Wallust** dynamic theming
- **PipeWire** audio stack
- **~105 curated packages** (lean live set — install more via `pacman -S`)

## Build Process

1. **Validation**: Checks archiso profile structure
2. **Package installation**: Downloads ~105 packages from Arch repositories
3. **Filesystem**: Creates squashed root filesystem
4. **Boot configuration**: Configures systemd-boot for UEFI
5. **ISO generation**: Creates bootable ISO image

## Output

- **Location**: `out/sigmaos-desktop-YYYYMMDD-x86_64.iso`
- **Size**: ~2 GB (lean live image; was ~5 GB before the package trim)
- **Retention**: 7 days (GitHub Actions)

## Testing in QEMU

```bash
qemu-img create -f qcow2 /tmp/sigmaos_test.qcow2 32G
qemu-system-x86_64 \
  -m 4096 \
  -enable-kvm \
  -drive file=/tmp/sigmaos_test.qcow2,format=qcow2,if=virtio \
  -cdrom out/sigmaos-desktop-YYYYMMDD-x86_64.iso \
  -boot d
```

## Troubleshooting

### Docker permission denied
```bash
sudo usermod -aG docker $user
# Log out and back in
```

### mkarchiso not found
```bash
sudo pacman -S archiso  # On Arch only
```

### Build fails
Check `out/build.log` for errors

## Verified Build Status (2026-11-20)

The ISO was built end-to-end in Docker and **verified booting in QEMU (UEFI)
to the Hyprland desktop** (SigmaOS wallpaper, autostart session).

Output: `out/sigmaos-desktop-2026.11.20-x86_64.iso` (~5 GB full set; the package trim in `main` produces a leaner ~2 GB image on the next build).

### Fixes required to reach a bootable image

1. **openssl/archiso version conflict** — `archlinux:latest` ships openssl 4.x
   which breaks archiso deps. `build_archiso.sh` pins `openssl-3.6.5` and
   `archiso-91` from the Arch archive.
2. **mkinitcpio hooks** — the live initramfs needs the `mkinitcpio-archiso`
   package (provides `archiso`, `archiso_loop_mnt`, `archiso_pxe_*` hooks).
   Without it the initramfs could not find the squashfs → emergency shell.
   `mkinitcpio.conf` HOOKS now uses the standard archiso set.
3. **Microcode initrds** — `intel-ucode`/`amd-ucode` must be in
   `packages.x86_64` AND their `.img` files present inside `efiboot.img`
   (UEFI resolves `/sigmaos/boot/*` on the FAT volume, not ISO9660).
4. **Kernel image** — `customize_airootfs.sh` copies the real `vmlinuz` to
   `/boot/vmlinuz-linux` (not a symlink) and regenerates initramfs.
5. **Packages** — removed AUR-only (`wallust`, `wlogout`) and ambiguous
   `cargo`; added `syslinux`, `gptfdisk`, ucode, `mkinitcpio-archiso`.
6. **Mirrors** — `mirrorlist` leads with non-stalling mirrors;
   `pacman.conf` is self-contained (official repos only, no dead `[sigmaos]`).

### Build notes

- Persistent pacman cache at `work/pacman-cache/` avoids re-downloading ~3 GB.
- `work/iso-work` is cleaned each build (stale `_run_once` markers break
  `pacman-conf` generation).
- Squashfs uses zstd level 19 — compression is the slowest step (~50 min).

## Quick-Setup Live Experience (2026-11-20)

The live ISO now boots **straight to the Hyprland desktop** — no shell, no
setup wizard:

- `~/.config/hypr/` is the real Hyprland config path (was wrongly
  `~/.config/hyprland/` and silently ignored).
- `.bash_profile` autostarts Hyprland on tty1 (`XDG_VTNR=1`); SSH/other VTs
  still give a normal shell.
- `systemd-firstboot.service` is masked — the interactive "Initial Setup"
  TUI no longer blocks boot (machine-id is `uninitialized` on live media).
- `/etc/motd` shows install/shell/help hints on first login.
- Static SigmaOS wallpaper bundled (wallust is not in official repos).

### Download — GitHub Release
`SigmaOS Desktop 2026.11.20` is published with the ISO split into 3 parts
(GitHub 2 GB/asset limit) + sha256 checksums:
https://github.com/AaryanSinghChauhan09/SigmaOS/releases/tag/sigmaos-desktop-2026.11.20-live

Reassemble (helper script in the repo, or manual `cat`):
```bash
git clone https://github.com/AaryanSinghChauhan09/SigmaOS && cd SigmaOS
./scripts/reassemble-iso.sh /path/to/downloaded/parts
```
```bash
# manual
cat sigmaos-desktop-2026.11.20-x86_64.iso.00.part \
    sigmaos-desktop-2026.11.20-x86_64.iso.01.part \
    sigmaos-desktop-2026.11.20-x86_64.iso.02.part \
    > sigmaos-desktop-2026.11.20-x86_64.iso
sha256sum -c sigmaos-desktop-2026.11.20-x86_64.iso.sha256
```

## Booting the ISO — requirements & troubleshooting

If the ISO "doesn't boot at all", check these in order — they are the
most common causes:

1. **Secure Boot is ON (most common).** The ISO is **unsigned**. With
   Secure Boot enabled the firmware rejects it before any boot — black
   screen, "Secure Boot violation", or instant reboot. **Disable Secure
   Boot** in BIOS/UEFI setup (or set boot to "Other OS"/"Custom").
2. **Wrong boot mode.** Use **UEFI** boot — it is verified working. This
   build had a BIOS/Legacy bootloader label bug (fixed in `main` for the
   next ISO); prefer UEFI.
3. **Parts not reassembled.** Flashing a `.part` file directly gives a
   non-bootable stick. Always join the parts first (see above) and verify
   the SHA-256.
4. **Written in the wrong mode.** Use `dd`, Rufus (DD mode), balenaEtcher,
   or Ventoy. Avoid ISO-mode writes that hide the EFI system partition.

After booting (UEFI, Secure Boot off) the live env decompresses the
squashfs image — first boot can take 30–60 s. You should land on the **Hyprland
desktop**; `Super+Enter` opens a terminal, other VTs/SSH give a shell.

### Installer in the live session
`sigmaos-install` is a real **one-step installer** (Btrfs + GRUB + Hyprland)
built on Arch's `arch-install-scripts` (`pacstrap`/`arch-chroot`/`genfstab`).
It partitions GPT (1 GiB ESP + Btrfs `@/@home/@snapshots/@var_log`),
pacstraps ~65 packages (incl. `intel-ucode`/`amd-ucode`), installs GRUB
for UEFI, generates the initramfs, strips the build-time `IgnorePkg` pin,
carries the full SigmaOS `/etc/skel` (Hyprland, Waybar, Wallust, starship,
bash/zsh configs) plus the `sigmaos-*` tools, systemd units, and pacman
hooks into the target, and prompts for a root password, username **and
that user's password** (required — sudo cannot authenticate without one;
passwords are piped to `chpasswd` via stdin, never on the command line) —
producing a bootable, SigmaOS-managed desktop in one pass.

It defaults to **dry-run** (writes nothing). A real install needs both
`--destructive` and `--confirm-disk <DEV>`:
```bash
sudo sigmaos-install --destructive --confirm-disk /dev/vda /dev/vda   # VM only
```

After install, `sigmaos-secureboot` (sbctl-based) can enrol a Machine
Owner Key and sign the ESP's `*.efi` binaries so Secure Boot can be
re-enabled: `sigmaos-secureboot all` (keys → sign → enrol).

### Secure-Boot-signed ISO variant

Each release also ships a `*-secureboot.iso` (signed `efiboot.img`:
systemd-boot loader + kernel EFI stub) plus `SigmaOS-SecureBoot-CA.crt`.
To boot it under Secure Boot, enrol the cert **once** per machine — copy
the `.crt` to removable media and use the firmware's "Enroll Key" /
"Install Custom Certificate" option, or via `sbctl enroll-keys` on an
installed system. If no release key is configured, a per-build key is
used and its cert is published with the release.

## Boot repair — 2026-11-20 (post-release audit)

A teardown of the published `2026.11.20` ISO showed it could **not** boot
to the desktop on either firmware path. Three independent defects were
found and fixed in `main` (commit `958f09a`); **a rebuild is required**
before the fixes reach a release.

### Defect 1 — BIOS/syslinux dead loop
Custom syslinux configs used ISO-root-relative paths
(`boot/syslinux/vesamenu.c32`, `boot/syslinux/splash.png`). isolinux
resolves config paths relative to `/boot/syslinux/`, so the COM32 load
failed and BIOS boot printed `Failed to load COM32 file
boot/syslinux/vesamenu.c32` forever.
**Fix:** replaced with the upstream archiso releng syslinux configs
(whichsys.c32 firmware/PXE/local selector, chain.c32, memtest, HDT,
`SERIAL 0 115200`), rebranded to SigmaOS, and shipped `splash.png`.
Verified in QEMU: the SigmaOS boot menu renders on BIOS.

### Defect 2 — initramfs had no archiso hooks and no disk drivers
The shipped `initramfs-linux.img` was generated with
`HOOKS="udev keymap consolefont"` only — `archiso`/`archiso_loop_mnt`
were absent, and the module set contained no storage drivers. The kernel
found **zero block devices** and dropped to an emergency shell on both
UEFI and BIOS paths.
**Fix:** `mkinitcpio.conf` now lists every required `.ko` storage driver
explicitly in `MODULES=` (`ata_piix ata_generic pata_acpi pata_oldpiix
sr_mod cdrom isofs usb-storage uas nvme vmd mmc_core mmc_block loop
dm-snapshot overlay`). Only real modules are listed — `ahci`, `sd_mod`,
`virtio_blk`, `virtio_scsi`, `btrfs`, `zstd` are built into the Arch
kernel. `customize_airootfs.sh` now **verifies** both initramfs images
contain the archiso hooks and `sr_mod`/`ata_piix`/`isofs`/`cdrom`, and
aborts the build on regression — this failure mode can no longer ship
silently.

### Defect 3 — pacman hooks referenced missing binaries
`05/95-sigmaos-snapshot-*.hook`, `clean_package_cache.hook`,
`sigmaos-post-upgrade.hook`, `sigmaos-update.service/.timer`, and
`sigmaos-provision-owner.service` all called programs that were not in
the image (`sigmaos-snapshot`, `paccache`, `sigmaos-update`,
`sigmaos-provision-owner`).
**Fix:** shipped working implementations — the canonical
`bin/sigmaos-snapshot` (btrfs pre/post-transaction snapshots with
retention; its `hook` subcommand now always exits 0 so it can never
abort a pacman transaction), a self-contained ISO variant of
`sigmaos-update`, `sigmaos-provision-owner` for first boot, and
`pacman-contrib` for `paccache`.

### Also fixed
- systemd-boot entries use a single `initrd` line (ucode is embedded by
  the mkinitcpio `microcode` hook), matching upstream archiso.
- `/etc/sudoers.d/wheel` tightened from `NOPASSWD: ALL` to standard sudo.
- New skel shell configs: `.bashrc` (completion + starship), `.zshrc`,
  `.config/starship.toml` (SigmaOS prompt).
- `scripts/sigmaos_doctor.sh` now checks the real shipped configs
  (`etc/skel/.config`) instead of the archived `config/omarchy/` tree —
  doctor reports 0 failures.

### Rebuild & verify
```bash
cd SigmaOS
sudo scripts/build_archiso.sh --docker   # needs Docker access
# then:
qemu-system-x86_64 -m 4096 -enable-kvm \
  -cdrom out/sigmaos-desktop-*-x86_64.iso -boot d
```
The build now fails fast if the initramfs regresses; if it succeeds,
expect: BIOS menu → kernel → archiso_loop_mnt finds the media →
squashfs mounts → tty1 autologin → Hyprland.

## Automated Boot Verification (CI)

Every ISO build now runs a **real QEMU boot test** before a release is
published (`scripts/ci/qemu_iso_boot.sh`):

- Extracts `vmlinuz-linux` + `initramfs-linux.img` from the built ISO.
- Boots them in QEMU (KVM locally, TCG on GitHub runners) with the ISO
  attached as cdrom and `console=ttyS0`.
- **Passes** only when a userspace marker appears on serial (login
  prompt / systemd target / SigmaOS banner).
- **Fails fast** on kernel panic, `Failed to mount`, or emergency shell.

The `SigmaOS QEMU Boot Smoke Test` workflow runs automatically after each
successful `Build SigmaOS ISO` run (`workflow_run`), and nightly against
the latest published release (downloaded parts are reassembled and
SHA-256 verified first). The previous smoke "test" was a stub that only
printed markers — it has been removed.

Local usage:

```bash
bash scripts/ci/qemu_iso_boot.sh out/sigmaos-desktop-*-x86_64.iso
# or test the latest published release (auto-download + verify):
bash scripts/ci/qemu_boot_smoke.sh
```
