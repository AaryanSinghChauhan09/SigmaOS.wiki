# SigmaOS-system-service-4

**Engine:** `system_core`  
**Category:** System Services  
**Language:** unknown

Consolidated into SigmaOS-system-service (archived duplicate).

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-system-service-4

## API surface

- enum `UnitError`
- struct `Unit`
- enum `UnitKind`
- fn `from_name()`
- fn `as_str()`
- fn `parse_unit()`
- fn `load_unit()`
- fn `get_all()`
- fn `get()`
- fn `deps()`
- fn `has_exec()`
- struct `Finding`
- enum `Severity`
- fn `label()`
- fn `lint()`
- fn `analyze_verify()`
- fn `systemctl_cat()`
- fn `default_unit_dirs()`
