# SigmaOS-uefi-runtime

**Engine:** `boot`  
**Category:** Boot  
**Language:** rust

UEFI runtime services: capsule updates and variables

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-uefi-runtime

## API surface

- struct `RuntimeService`
- struct `Event`
- struct `UefiRuntime`
- enum `UefiRuntimeError`
- fn `add_event()`
- fn `add_runtime_service()`
- fn `event_count()`
- fn `get_event()`
- fn `get_runtime_service()`
- fn `new()`
- fn `runtime_service_count()`
