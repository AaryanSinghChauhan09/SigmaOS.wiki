# SigmaOS-runlevel

**Engine:** `common_lib`  
**Category:** System  
**Language:** rust

SysV runlevel state machine and transition rules for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-runlevel

## API surface

- struct `TransitionError`
- struct `RunlevelManager`
- struct `RunlevelTransition`
- enum `Runlevel`
- fn `as_char()`
- fn `boot()`
- fn `current()`
- fn `default()`
- fn `enter()`
- fn `is_single_user()`
- fn `is_terminal()`
- fn `new()`
- fn `parse()`
- fn `previous()`
- fn `resolve()`
- fn `set_default()`
