# SigmaOS-fprintd

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS SigmaOS-fprintd component

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-fprintd

## API surface

- enum `SensorType`
- enum `DeviceState`
- struct `FingerprintDevice`
- fn `new()`
- fn `has_capacity()`
- fn `is_enrollable()`
- struct `FingerprintTemplate`
- fn `is_valid_finger()`
- enum `AuthResult`
- fn `is_success()`
- struct `AuthSession`
- struct `FingerprintService`
- fn `start()`
- fn `stop()`
- fn `is_running()`
- fn `add_device()`
- fn `remove_device()`
- fn `get_device()`
- fn `list_devices()`
- fn `claim_device()`
- fn `release_device()`
- fn `enroll()`
- fn `delete_template()`
- fn `list_fingerprints()`
- fn `start_auth()`
- fn `complete_auth()`
- fn `get_auth_result()`
- fn `cancel_auth()`
- fn `list_sessions()`
- fn `has_fingerprints()`
- fn `save_to()`
- fn `load_from()`
- enum `FprintdError`
