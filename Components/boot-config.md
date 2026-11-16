# SigmaOS-boot-config

**Engine:** `kernel_core`  
**Category:** System Services  
**Language:** rust

A Rust library for modeling boot-menu settings, kernel parameters, and boot entries. BootConfigManager stores these values, builds a kernel command line, generates GRUB-style configuration text, and reports validation messages.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-boot-config

## API surface

- struct `BootConfigItem`
- struct `BootConfigConfig`
- struct `BootConfigManager`
- enum `BootConfigError`
- fn `add_config()`
- fn `add_item()`
- fn `config_count()`
- fn `count()`
- fn `get_item()`
- fn `new()`
- fn `set_enabled()`
