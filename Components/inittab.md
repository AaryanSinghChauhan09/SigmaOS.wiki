# SigmaOS-inittab

**Engine:** `common_lib`  
**Category:** System  
**Language:** rust

SysV inittab parser and runlevel action dispatcher for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-inittab

## API surface

- struct `InittabEntry`
- struct `ParseError`
- enum `Action`
- fn `applies_to()`
- fn `default_runlevel()`
- fn `entry_actions()`
- fn `is_entry_action()`
- fn `is_respawn_action()`
- fn `parse()`
- fn `respawn_table()`
