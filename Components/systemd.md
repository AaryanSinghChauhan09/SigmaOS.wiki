# SigmaOS-systemd

**Engine:** `unit_manager`  
**Category:** System Services  
**Language:** shell

systemd unit manager: units, targets, dependencies

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-systemd

## API surface

- enum `UnitType`
- enum `UnitState`
- enum `DependencyType`
- enum `RestartPolicy`
- struct `Unit`
- fn `new()`
- fn `with_description()`
- fn `with_exec_start()`
- fn `with_exec_stop()`
- fn `with_restart_policy()`
- fn `add_dependency()`
- fn `enable()`
- fn `disable()`
- fn `start()`
- fn `activate()`
- fn `stop()`
- fn `deactivate()`
- fn `fail()`
- struct `Target`
- fn `add_unit()`
- struct `SigmaSystemd`
- fn `create_unit()`
- fn `get_unit()`
- fn `get_unit_mut()`
- fn `list_units()`
- fn `list_units_by_type()`
- fn `list_units_by_state()`
- fn `remove_unit()`
- fn `enable_unit()`
- fn `disable_unit()`
- fn `start_unit()`
- fn `stop_unit()`
- fn `fail_unit()`
- fn `create_target()`
- fn `get_target()`
- fn `get_target_mut()`
- fn `list_targets()`
- fn `add_unit_to_target()`
- fn `activate_target()`
- fn `deactivate_target()`
