# SigmaOS-efi-variables

**Engine:** `boot`  
**Category:** Boot  
**Language:** rust

efi variables component

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-efi-variables

## API surface

- struct `EfiVar`
- fn `is_boot_service()`
- fn `is_runtime()`
- fn `is_nonvolatile()`
- fn `utf16_string()`
- fn `boot_description()`
- fn `parse_var()`
- fn `scan()`
- fn `guid_name()`
- fn `secureboot_state()`
- fn `boot_order()`
- fn `boot_entries()`
