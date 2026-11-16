# SigmaOS-ld-so

**Engine:** `runtime`  
**Category:** System Libraries  
**Language:** rust

Dynamic linker/loader: symbol resolution and relocation

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-ld-so

## API surface

- struct `LdSoItem`
- struct `Event`
- struct `LdSo`
- enum `LdSoError`
- fn `add_event()`
- fn `add_ld_so_item()`
- fn `event_count()`
- fn `get_event()`
- fn `get_ld_so_item()`
- fn `ld_so_item_count()`
- fn `new()`
