# SigmaOS-bios-boot

**Engine:** `boot`  
**Category:** Boot  
**Language:** rust

bios boot component

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-bios-boot

## API surface

- enum `BootError`
- struct `BootEntry`
- fn `parse_line()`
- struct `BootStatus`
- struct `BiosBoot`
- fn `new()`
- fn `status()`
- fn `status_verbose()`
- fn `entries()`
- fn `create()`
- fn `delete()`
- fn `boot_next()`
- fn `set_boot_order()`
- fn `set_timeout()`
- fn `parse_status()`
