# SigmaOS Build Pipeline

End-to-end path from source to bootable image, one repo per stage:

| Stage | Repo | Role |
|---|---|---|
| Cross-compile config | `SigmaOS-toolchain` | Target triples, flag profiles, target-spec JSON, sysroot layout |
| Unified build | `SigmaOS-workspace` | Cargo workspace unifying 13 core component repos via `crates/` symlinks |
| Initramfs image | `SigmaOS-initramfs` (+ `mkinitramfs` bin in workspace) | cpio `newc` archive builder, `pack_dir` staging |
| Rootfs staging | `SigmaOS-sysroot` | `boot/`, `usr/bin/`, `etc/` assembly, collision checks, `MANIFEST` |
| Boot entries | `SigmaOS-boot-manager` (`esp` module) | systemd-boot `loader/entries/*.conf` install, idempotent |
| Disk image | `SigmaOS-image` | GPT partition table (protective MBR + EFI PART header + entries), ESP/rootfs layout, payload staging, deterministic GUID/CRC |
| POSIX ABI | `SigmaOS-posix` | Errno table, x86_64 syscall numbers, path normalization, stat |
| Syscall dispatch | `SigmaOS-sys` | `SyscallTable`, `SyscallHandler`, errno mapping, capabilities |

Kernel-paradigm layers: VFS (`SigmaOS-vfs`), CFS scheduler (`SigmaOS-scheduler`), kobject driver model (`SigmaOS-driver-framework`), IRQ top/bottom-half (`SigmaOS-interrupt`), systemd-style init units (`SigmaOS-init`), allocators (`SigmaOS-allocators`), POSIX coreutils (`SigmaOS-coreutils`).

All repos: Rust 2021, deterministic `cargo test`, canonical `main` branch.
