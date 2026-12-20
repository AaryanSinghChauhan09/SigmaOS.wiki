# SigmaOS-aptkit

**Engine:** `sources_manager`  
**Category:** Package Management  
**Language:** unknown

APT kit component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-aptkit

## API surface

- enum `AptkitError`
- enum `Op`
- fn `action()`
- struct `Transaction`
- fn `new()`
- fn `push()`
- fn `install()`
- fn `remove()`
- fn `purge()`
- fn `upgrade()`
- fn `ops()`
- fn `is_empty()`
- fn `argv_groups()`
- struct `Aptkit`
- fn `simulate()`
- fn `commit()`
