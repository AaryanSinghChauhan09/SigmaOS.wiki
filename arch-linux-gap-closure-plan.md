# SigmaOS & Arch Linux Ecosystem Gap Closure — Architecture Plan

## Repository Context
- **Component**: Arch Linux Compatibility & Sovereignty Layer
- **Integration**: `iso/archiso`, `pkgs/sigmaos-*`, `config/arch/`, `scripts/`
- **License**: GPL-3.0-or-later
- **Branch**: `main`

## Scope & Boundaries
SigmaOS builds directly upon Arch Linux's rolling release foundations, ALPM package
format, and `archiso` releng profiles. This architecture plan establishes full parity
between SigmaOS and upstream Arch Linux, closing all gaps across bootloaders, initramfs,
pacman package management, AUR access, and automated system deployment.

## Architecture Tree
```
SigmaOS/
├── iso/archiso/
│   ├── profiledef.sh           # Archiso profile manifest
│   ├── packages.x86_64         # Full Arch Linux package inventory
│   ├── pacman.conf             # Archiso ALPM repo configuration
│   ├── grub/
│   │   ├── grub.cfg            # UEFI/BIOS multi-boot menu
│   │   └── loopback.cfg        # Disk image loopback booter
│   ├── syslinux/
│   │   ├── syslinux.cfg        # BIOS syslinux loader
│   │   ├── archiso_sys-linux.cfg
│   │   └── archiso_pxe-linux.cfg
│   ├── efiboot/
│   │   └── loader/
│   │       ├── loader.conf     # systemd-boot configuration
│   │       └── entries/        # Boot loader entries
│   └── airootfs/
│       ├── etc/
│       │   ├── pacman.conf     # Full repo definitions ([core], [extra], [sigmaos])
│       │   ├── makepkg.conf    # Modern x86-64-v3 compiler optimizations
│       │   ├── pacman.d/hooks/ # Pacman transaction hooks
│       │   ├── mkinitcpio.conf # Modular initramfs hook pipeline
│       │   ├── os-release      # ID=sigmaos, ID_LIKE=arch
│       │   ├── hostname, hosts, fstab, locale.gen
│       │   └── sudoers.d/wheel # Sudo wheel access
│       └── usr/local/bin/
│           ├── sigmaos-install # Automated Btrfs/LUKS installer
│           ├── arch-chroot     # Container/chroot bridge
│           ├── pacstrap        # Rootfs bootstrapper
│           └── sigma-aur       # Lightweight AUR client
├── pkgs/
│   ├── sigmaos-base/           # Arch 'base' meta-package
│   ├── sigmaos-base-devel/     # Arch 'base-devel' meta-package
│   ├── sigmaos-linux/          # Hardened rolling kernel
│   ├── sigmaos-linux-headers/  # Kernel headers
│   ├── sigmaos-pacman/         # Pacman with sovereign overlay
│   ├── sigmaos-keyring/        # PQC & PGP keyring
│   └── sigmaos-mirrorlist/     # Geo-distributed mirrorlist
└── scripts/
    ├── build_archiso.sh        # Reproducible ISO builder
    └── repo_sync.sh            # ALPM database generator
```

## Principles Applied
- **Minimal Kernel Philosophy & Gall's Law**: Start with proven Arch Linux rolling base.
- **Cache Conscious Design**: `makepkg.conf` uses `-march=x86-64-v3 -O3 -pipe` and multi-threaded zstd.
- **Fail-Fast System**: Automated installer checks block devices, validates GPT tables, and stops on error.
- **Declarative Package Configuration**: Every tool, driver, and kernel extension has a standard `PKGBUILD`.
- **AAA Testing Discipline**: Parity test asserts every bootloader file, pacman config, and systemd unit.

## 10 PR Sequence
1. `feat(archiso): implement complete GRUB, Syslinux, and EFIBoot bootloader configurations`
2. `feat(pacman): configure ALPM pacman.conf, makepkg.conf, and mirrorlists`
3. `feat(hooks): add pacman transaction hooks for mkinitcpio, paccache, and desktop database`
4. `feat(installer): add sigmaos-install automated Btrfs + LUKS partitioner and installer`
5. `feat(chroot): provide arch-chroot and pacstrap sovereign compatibility utilities`
6. `feat(aur): implement sigma-aur lightweight search and build helper`
7. `feat(pkgs): add sigmaos-base and sigmaos-base-devel meta-packages`
8. `feat(kernel): add sigmaos-linux and sigmaos-linux-headers recipes`
9. `feat(security): package sigmaos-keyring and pacman overlay configuration`
10. `test(parity): add 30-test AAA test suite validating full Arch Linux distribution parity`

## Governance
- Distribution Model: Rolling release following Arch Linux cadence.
- Repository Overlay: `[sigmaos]` repository layered atop upstream `[core]`, `[extra]`, `[multilib]`.
- All contributions must pass the AAA parity verification test suite before merge.
