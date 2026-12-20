# SigmaOS-daemon-apt

**Engine:** `sources_manager`  
**Category:** Package Management  
**Language:** shell

Privileged apt D-Bus daemon

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-daemon-apt

## API surface

- enum `DaemonError`
- enum `OpType`
- struct `PackageOp`
- fn `new()`
- enum `DaemonState`
- struct `AptDaemon`
- fn `state()`
- fn `submit_request()`
- fn `process_next()`
- fn `queue_len()`
- fn `pending()`
- fn `save_to()`
- fn `load_from()`
