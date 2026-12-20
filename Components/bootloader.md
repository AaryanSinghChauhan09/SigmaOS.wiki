# SigmaOS-bootloader

**Engine:** `bootloader`  
**Category:** System Services  
**Language:** shell

Bootloader configuration & chainload manager

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-bootloader

## API surface

- struct `BootEntry`
- struct `BootloaderConfig`
- enum `BootloaderError`
- fn `new()`
- fn `add_entry()`
- fn `set_default()`
- fn `set_timeout()`
- fn `default_entry()`
- trait `Bootloader`
- struct `SystemdBoot`
- struct `Grub`
- struct `BootloaderFactory`
- fn `create_bootloader()`
- struct `BootloaderManager`
- fn `manage_bootloader()`
- fn `manage_action()`
