# SigmaOS-inittab

**Engine:** `common_lib`  
**Category:** System  
**Language:** rust

SysV inittab parser and runlevel action dispatcher for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-inittab

## API surface

- struct `InittabItem`
- struct `Event`
- struct `Inittab`
- enum `InittabError`
- fn `add_event()`
- fn `add_inittab_item()`
- fn `event_count()`
- fn `get_event()`
- fn `get_inittab_item()`
- fn `inittab_item_count()`
- fn `new()`
