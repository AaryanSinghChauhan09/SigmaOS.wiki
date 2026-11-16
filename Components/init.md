# SigmaOS-init

**Engine:** `system_core`  
**Category:** System Services  
**Language:** rust

An evolving Rust library for system initialization and service/session models. It exposes SigmaInit through the InitSystem alias and includes service state and restart-policy types, systemd-style unit parsing and service structures, login session models, and timesyncd configuration.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-init

## API surface

- struct `RcService`
- struct `InitSupervisor`
- struct `Unit`
- struct `UnitGraph`
- enum `DepKind`
- enum `UnitError`
- fn `add()`
- fn `dep()`
- fn `describe()`
- fn `enable()`
- fn `enabled_service_count()`
- fn `enabled_startup_order()`
- fn `get()`
- fn `len()`
- fn `new()`
- fn `register_rc()`
- fn `startup_order()`
