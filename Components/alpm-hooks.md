# SigmaOS-alpm-hooks

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** rust

Arch runs executables from `/etc/pacman.d/hooks/` before and after package transactions. This crate models that mechanism: hooks declare when they run and receive transaction details on stdin.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-alpm-hooks

## API surface

- struct `Trigger`
- struct `Action`
- struct `HookFile`
- fn `parse()`
- fn `load()`
- fn `load_dir()`
- fn `matches()`
- fn `actions_for()`
- fn `transaction_parts()`
- enum `HookError`
- enum `HookWhen`
- struct `HookInput`
- fn `read_from()`
- struct `Hook`
