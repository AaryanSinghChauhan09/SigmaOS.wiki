# SigmaOS-arch-kernel

**Engine:** `kernel_core`  
**Category:** System Services  
**Language:** rust

A Rust library collecting kernel and Arch Linux inspired mechanisms, including a KUnit-style expectation runner, package transaction and dependency models, advisory tracking, signing policy models, initramfs hook configuration, rebuild ordering, package signoff, and reproducible-build records.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-arch-kernel

## API surface

- struct `ArchKernelItem`
- struct `ArchKernelConfig`
- struct `ArchKernelManager`
- enum `ArchKernelError`
- fn `add_config()`
- fn `add_item()`
- fn `config_count()`
- fn `count()`
- fn `get_item()`
- fn `new()`
- fn `set_enabled()`
