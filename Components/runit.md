# SigmaOS-runit

**Engine:** `Rust`  
**Category:** Init System  
**Language:** 

runit init system compatibility layer with service management, runlevels, dependency resolution, and service supervision

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-runit

## API surface

- struct `ServiceDir`
- fn `inspect()`
- fn `name()`
- fn `scan_services()`
- fn `active_services()`
- struct `SvCommand`
- struct `SvArgs`
- fn `parse_sv_args()`
- fn `plan_sv()`
- fn `status_line()`
- enum `SvParseError`
- fn `find_backend()`
- fn `run_backend()`
- enum `ServiceState`
- enum `RestartPolicy`
- struct `ServiceDef`
- fn `new()`
- struct `RunitSupervisor`
- fn `add_service()`
- fn `start()`
- fn `stop()`
- fn `handle_exit()`
- fn `running_count()`
- fn `status()`
