# SigmaOS-dpkg

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** rust

 dpkg component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-dpkg

## API surface

- struct `TriggerDirective`
- enum `TriggerError`
- fn `parse_triggers()`
- fn `interested()`
- fn `add_interest()`
- fn `clear()`
- fn `file_interests()`
- fn `add_file_interest()`
- fn `file_trigger_names()`
- fn `file_interested()`
- fn `clear_file_interest()`
- fn `remove_pkg()`
- fn `pending_names()`
- struct `Diversion`
- enum `DiversionError`
- struct `Diversions`
- fn `new()`
- fn `len()`
- fn `is_empty()`
- fn `iter()`
- fn `get()`
- fn `add()`
- fn `remove()`
- fn `diverted_name()`
- fn `load()`
- fn `save()`
- enum `AltError`
- enum `AltMode`
- fn `as_str()`
- struct `Choice`
- struct `Slave`
- struct `Alternative`
- fn `refresh()`
- fn `serialize()`
- fn `parse()`
- struct `Alternatives`
- fn `get_mut()`
- fn `install()`
- fn `set_mode()`
- fn `select()`
