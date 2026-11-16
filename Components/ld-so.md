# SigmaOS-ld-so

**Engine:** `runtime`  
**Category:** System Libraries  
**Language:** rust

Dynamic linker/loader: symbol resolution and relocation

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-ld-so

## API surface

- struct `LinkMap`
- struct `Event`
- struct `LdSo`
- enum `LdSoError`
- fn `add_event()`
- fn `add_link_map()`
- fn `event_count()`
- fn `get_event()`
- fn `get_link_map()`
- fn `link_map_count()`
- fn `new()`
