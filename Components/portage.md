# SigmaOS-portage

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** rust

Gentoo Portage package management compatibility layer with ebuild support, USE flags, and source-based compilation

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-portage

## API surface

- struct `PortageItem`
- struct `Event`
- struct `Portage`
- enum `PortageError`
- fn `add_event()`
- fn `add_portage_item()`
- fn `event_count()`
- fn `get_event()`
- fn `get_portage_item()`
- fn `new()`
- fn `portage_item_count()`
