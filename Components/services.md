# SigmaOS-services

**Engine:** `system_services`  
**Category:** System Services  
**Language:** rust

Network, audio, Bluetooth, power, authentication, storage, and backup services

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-services

## API surface

- enum `ServiceError`
- enum `ServiceCategory`
- enum `ServiceState`
- fn `is_active()`
- enum `RestartPolicy`
- struct `ServiceUnit`
- fn `new()`
- fn `with_dependency()`
- fn `with_restart_policy()`
- struct `ServiceSupervisor`
- fn `units()`
- fn `save_to()`
- fn `load_from()`
- fn `register()`
- fn `get()`
- fn `get_mut()`
- fn `count()`
- fn `active_count()`
- fn `validate_dependencies()`
- fn `start()`
- fn `stop()`
- fn `handle_failure()`
- fn `startup_order()`
