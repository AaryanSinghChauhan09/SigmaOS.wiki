# SigmaOS-power-profiles-daemon

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS SigmaOS-power-profiles-daemon component

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-power-profiles-daemon

## API surface

- enum `ServiceError`
- enum `ServiceState`
- struct `Service`
- fn `new()`
- fn `start()`
- fn `stop()`
- fn `state()`
- fn `name()`
- enum `Profile`
- fn `as_str()`
- fn `parse()`
- enum `Backend`
- fn `detect_backend()`
- fn `platform_profile_choices()`
- fn `platform_profile()`
- fn `apply_profile()`
- fn `current_profile()`
- struct `Component`
