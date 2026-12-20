# SigmaOS-grub

**Engine:** `bootloader`  
**Category:** System Services  
**Language:** shell

GRUB bootloader component for SigmaOS inspired by Arch Linux GRUB config

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-grub

## API surface

- enum `GrubError`
- struct `BootEntry`
- struct `GrubConfig`
- fn `new()`
- fn `add_entry()`
- fn `get_entry()`
- fn `list_entries()`
- fn `set_default()`
- fn `to_json()`
- fn `from_json()`
- fn `to_grub_cfg()`
