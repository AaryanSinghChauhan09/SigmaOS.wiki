# SigmaOS-app-runtime

**Engine:** `app_framework`  
**Category:** Applications  
**Language:** unknown

App runtime model: sandboxed execution, resource limits, D-Bus activation

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-app-runtime

## API surface

- enum `RuntimeError`
- enum `Capability`
- struct `ResourceLimits`
- fn `validate()`
- struct `AppManifest`
- fn `new()`
- fn `grant()`
- fn `has_capability()`
- enum `ProcessState`
- struct `RuntimeManager`
- fn `register()`
- fn `start()`
- fn `stop()`
- fn `state()`
- fn `check_permission()`
- fn `list_apps()`
- fn `running_count()`
