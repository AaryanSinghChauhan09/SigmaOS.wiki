# SigmaOS-core

**Engine:** `core_platform`  
**Category:** System Services  
**Language:** rust

Boot, kernel boundary, init, ABI contracts, and base system

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-core

## API surface

- enum `ComponentError`
- struct `State`
- fn `start()`
- fn `stop()`
- enum `UnitStatus`
- struct `SystemUnit`
- struct `InitSupervisor`
- fn `new()`
- fn `start_unit()`
- fn `stop_unit()`
- fn `start_target()`
- fn `all_active()`
- fn `target()`
- struct `AbiVersion`
- fn `is_compatible_with()`
- struct `AbiRegistry`
- fn `verify_contract()`
- fn `contract_count()`
- struct `Service`
- fn `is_running()`
- fn `config()`
- enum `BootState`
- struct `BootStage`
- struct `BootManager`
- fn `state()`
- fn `execute_next_stage()`
- fn `boot_all()`
- trait `Component`
- enum `ComponentStatus`
- struct `CoreComponent`
- fn `from_config_file()`
- struct `Config`
- fn `validate()`
- fn `from_file()`
- fn `to_file()`
