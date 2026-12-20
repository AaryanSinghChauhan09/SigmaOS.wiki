# SigmaOS-anything-as-a-service

**Engine:** `compiler_toolchain`  
**Category:** Compilers  
**Language:** rust

Lifecycle state machine (idle -> running -> stopped) with fail-fast transitions.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-anything-as-a-service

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
