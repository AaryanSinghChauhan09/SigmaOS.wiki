# Arch / Debian Parity Status

Audit of SigmaOS component coverage vs Arch Linux and Debian core functionality.

## Implemented this cycle

| Area | Repo | Status |
|---|---|---|
| C library (glibc) | `SigmaOS-glibc` | Real impl: string/stdlib/ctype/errno/stdio + arena malloc, 11 tests |
| C library (musl) | `SigmaOS-musl` | mallocng group/slot allocator, 7 tests |
| ELF format | `SigmaOS-elf` | ELF64 headers/phdrs/shdrs/symbols, PT_LOAD, validation — binfmt_elf model, 5 tests |
| POSIX ABI | `SigmaOS-posix` | modularised: errno/syscall/path/stat modules, errno table, x86_64 syscalls (~330), path norm, stat |
| Syscall dispatch | `SigmaOS-sys` | SyscallTable, handlers, capabilities |
| VFS | `SigmaOS-vfs` | mounts, longest-prefix, FileSystemNode trait |
| Scheduler | `SigmaOS-scheduler` | CFS vruntime/weights/runqueue |
| Drivers | `SigmaOS-driver-framework` | kobject/bus/device/driver, modalias |
| IRQ | `SigmaOS-interrupt` | top/bottom-half split |
| Init | `SigmaOS-init` | systemd-style unit graph, topo sort |
| Allocators | `SigmaOS-allocators` | buddy + slab/slub |
| Initramfs | `SigmaOS-initramfs` | cpio newc builder + pack_dir |
| Toolchain | `SigmaOS-toolchain` | triples, flag profiles, target-spec JSON |
| Sysroot | `SigmaOS-sysroot` | staged rootfs + MANIFEST |
| Disk image | `SigmaOS-image` | GPT MBR+header+entries, payload staging |
| Boot | `SigmaOS-boot-manager` | systemd-boot ESP install |
| Workspace | `SigmaOS-workspace` | 13-member cargo workspace + mkinitramfs |
| Package mgmt | `SigmaOS-pacman`/`apt`/`dpkg` | pacman rewired: lib now exposes real pacman/package/cache/installer modules (was orphaned stub), latent borrow/type errors fixed, 16 tests |
| Init system | `SigmaOS-systemd` | pre-existing (974 lines) |

## Known gaps

- `SigmaOS-libc` stub mapped to `SigmaOS-glibc` in consolidation-map v4
- Locale/i18n, NSS, iconv depth in libc
- Full filesystem drivers (ext4/btrfs write paths)
