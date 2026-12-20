# SigmaOS-boot-manager

**Engine:** `sysadmin`  
**Category:** System Services  
**Language:** unknown

Boot manager component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-boot-manager

## API surface

- enum `OsKind`
- fn `label()`
- struct `BootEntry`
- fn `linux()`
- fn `sigmaos()`
- fn `recovery()`
- fn `with_cmdline()`
- fn `with_initrd()`
- fn `with_order()`
- fn `with_boot_count()`
- enum `BootError`
- struct `BootConfig`
- struct `SigmaOSBootManager`
- fn `new()`
- fn `config()`
- fn `config_mut()`
- fn `booted_entry()`
- fn `add()`
- fn `remove()`
- fn `get()`
- fn `get_mut()`
- fn `entries()`
- fn `all_entries()`
- fn `count()`
- fn `set_default()`
- fn `boot_attempt()`
- fn `mark_boot_success()`
- fn `counting_entries()`
- fn `next_boot()`
- fn `is_bootable()`
- fn `render_entries()`
- fn `save_to()`
- fn `load_from()`
- fn `state_path()`
- fn `seeded()`
- fn `status_line()`
