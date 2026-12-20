# SigmaOS-drivers

**Engine:** `driver_manager`  
**Category:** Drivers & Hardware  
**Language:** shell

Detect & install proprietary drivers

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-drivers

## API surface

- struct `State`
- fn `start()`
- fn `stop()`
- enum `DriverError`
- trait `Driver`
- struct `DriverManager`
- fn `new()`
- fn `register_driver()`
- fn `add_device()`
- fn `driver_count()`
- fn `device_count()`
- fn `probe_all()`
- fn `unbind()`
- fn `device_tree()`
- fn `device()`
- fn `devices()`
- fn `bound_devices()`
- struct `Device`
- enum `DeviceState`
- fn `with_compatible()`
- fn `with_resource()`
- fn `matches_compatible()`
