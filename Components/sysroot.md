# SigmaOS-sysroot

**Engine:** `toolchain`  
**Category:** Compilers  
**Language:** rust

Assembles the directory tree that becomes the bootable system: ```text <sysroot>/ boot/vmlinuz-<triple> kernel image boot/initramfs-<triple>.img initramfs archive usr/bin/… userland binaries (coreutils…) usr/lib/… libraries etc/… configuration ```

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-sysroot

## API surface

- enum `SysrootError`
- struct `ManifestEntry`
- struct `Sysroot`
- fn `open()`
- fn `verify()`
- fn `root()`
- fn `stage_file()`
- fn `stage_dir()`
- fn `manifest()`
- fn `total_bytes()`
- fn `write_manifest_file()`
