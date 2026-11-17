# SigmaOS-omarchy-service-manager

**Engine:** `service_manager`  
**Category:** Utilities  
**Language:** `rust`

Service Manager for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-service-manager

## API surface

- struct `Unit`
- struct `OmarchyServiceManager`
- enum `UnitKind`
- enum `UnitState`
- enum `RestartPolicy`
- enum `ServiceError`
- fn `label()`
- fn `is_active()`
- fn `is_failed()`
- fn `new()`
- fn `full_name()`
- fn `add_unit()`
- fn `get()`
- fn `get_mut()`
- fn `units()`
- fn `start()`
- fn `stop()`
- fn `restart()`
- fn `reload()`
- fn `mark_failed()`
- fn `enable()`
- fn `disable()`
- fn `is_enabled()`
- fn `add_dependency()`
- fn `has_cycle()`
- fn `start_target()`
- fn `list_units()`
- fn `failed()`
- fn `active()`
- fn `unit_line()`
- fn `save_to()`
- fn `load_from()`
- fn `state_path()`
- fn `status_line()`
- fn `describe()`
