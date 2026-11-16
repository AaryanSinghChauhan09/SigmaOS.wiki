# SigmaOS-runlevel

**Engine:** `common_lib`  
**Category:** System  
**Language:** rust

SysV runlevel state machine and transition rules for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-runlevel

## API surface

- struct `RunlevelItem`
- struct `Event`
- struct `Runlevel`
- enum `RunlevelError`
- fn `add_event()`
- fn `add_runlevel_item()`
- fn `event_count()`
- fn `get_event()`
- fn `get_runlevel_item()`
- fn `new()`
- fn `runlevel_item_count()`
