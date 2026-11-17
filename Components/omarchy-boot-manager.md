# SigmaOS-omarchy-boot-manager

**Engine:** `boot_manager`  
**Category:** Utilities  
**Language:** `rust`

Boot Manager for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-boot-manager

## API surface

- struct `BootEntry`
- struct `BootConfig`
- struct `OmarchyBootManager`
- enum `OsKind`
- enum `BootError`
- fn `label()`
- fn `linux()`
- fn `sigmaos()`
- fn `recovery()`
- fn `with_cmdline()`
- fn `with_initrd()`
- fn `with_order()`
- fn `with_boot_count()`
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
