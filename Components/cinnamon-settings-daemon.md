# SigmaOS-cinnamon-settings-daemon

**Engine:** `configurator`  
**Category:** System Services  
**Language:** rust

Part of SigmaOS multi-repository architecture.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-cinnamon-settings-daemon

## API surface

- struct `ServiceRecord`
- enum `SupervisorError`
- fn `state_dir()`
- fn `pid_alive()`
- fn `start()`
- fn `stop()`
- fn `status()`
- fn `is_running()`
- fn `list()`
- enum `ServiceError`
- enum `ServiceState`
- struct `Service`
- fn `new()`
- fn `state()`
- fn `name()`
- struct `Component`
