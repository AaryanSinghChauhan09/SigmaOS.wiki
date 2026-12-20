# SigmaOS-apm-agent

**Engine:** `service_daemon`  
**Category:** System Services  
**Language:** rust

Lifecycle state machine (idle -> running -> stopped) with fail-fast transitions.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-apm-agent

## API surface

- enum `ServiceError`
- enum `ServiceState`
- fn `from_name()`
- fn `name()`
- struct `Service`
- fn `new()`
- fn `start()`
- fn `stop()`
- fn `state()`
- enum `AgentError`
- struct `Agent`
- fn `add()`
- fn `remove()`
- fn `restart()`
- fn `status()`
- fn `services()`
- fn `len()`
- fn `is_empty()`
- fn `save_to()`
- fn `load_from()`
- struct `Component`
