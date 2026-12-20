# SigmaOS-efivar

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS SigmaOS-efivar component

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-efivar

## API surface

- fn `parse_guid()`
- fn `filename()`
- fn `parse_filename()`
- fn `read_all()`
- fn `read_one()`
- fn `write_one()`
- fn `find_by_name()`
- struct `EfiGuid`
- fn `guid_string()`
- fn `parse()`
- struct `EfiVariable`
- fn `is_nonvolatile()`
- fn `is_readonly()`
- fn `is_append()`
- fn `as_u16_array()`
- fn `as_utf16()`
- fn `as_utf8()`
- fn `as_u8()`
- fn `as_u32()`
- struct `EfiStore`
- fn `new()`
- fn `set()`
- fn `get()`
- fn `get_by_name()`
- fn `delete()`
- fn `list()`
- fn `list_by_guid()`
- fn `list_by_prefix()`
- fn `boot_order()`
- fn `set_boot_order()`
- fn `secure_boot_enabled()`
- fn `set_secure_boot()`
- fn `setup_mode()`
- fn `boot_entry()`
- fn `set_boot_entry()`
- enum `EfiError`
