# SigmaOS-timeshift

**Engine:** `snapshot`  
**Category:** Utilities  
**Language:** rust

System snapshot and restore tool using rsync-style and Btrfs snapshot modes, inspired by Linux Mint Timeshift

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-timeshift

## API surface

- struct `Plan`
- struct `Component`
- enum `PlanError`
- fn `add_step()`
- fn `is_empty()`
- fn `len()`
- fn `new()`
- fn `run()`
- fn `validate()`
