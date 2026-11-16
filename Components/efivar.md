# SigmaOS-efivar

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS SigmaOS-efivar component

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-efivar

## API surface

- struct `EfiGuid`
- struct `EfiVariable`
- struct `EfiStore`
- enum `EfiError`
- fn `as_u16_array()`
- fn `as_u32()`
- fn `as_u8()`
- fn `as_utf16()`
- fn `as_utf8()`
- fn `boot_entry()`
- fn `boot_order()`
- fn `delete()`
- fn `get()`
- fn `get_by_name()`
- fn `is_append()`
- fn `is_nonvolatile()`
- fn `is_readonly()`
- fn `list()`
- fn `list_by_guid()`
- fn `list_by_prefix()`
- fn `new()`
- fn `secure_boot_enabled()`
- fn `set()`
- fn `set_boot_entry()`
- fn `set_boot_order()`
- fn `set_secure_boot()`
- fn `setup_mode()`
- fn `to_string()`
