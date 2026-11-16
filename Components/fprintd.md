# SigmaOS-fprintd

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS SigmaOS-fprintd component

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-fprintd

## API surface

- struct `FingerprintDevice`
- struct `FingerprintTemplate`
- struct `AuthSession`
- struct `FingerprintService`
- enum `SensorType`
- enum `DeviceState`
- enum `AuthResult`
- enum `FprintdError`
- fn `add_device()`
- fn `cancel_auth()`
- fn `claim_device()`
- fn `complete_auth()`
- fn `delete_template()`
- fn `enroll()`
- fn `get_auth_result()`
- fn `get_device()`
- fn `has_capacity()`
- fn `has_fingerprints()`
- fn `is_enrollable()`
- fn `is_running()`
- fn `is_success()`
- fn `is_valid_finger()`
- fn `list_devices()`
- fn `list_fingerprints()`
- fn `list_sessions()`
- fn `new()`
- fn `release_device()`
- fn `remove_device()`
- fn `start()`
- fn `start_auth()`
- fn `stop()`
