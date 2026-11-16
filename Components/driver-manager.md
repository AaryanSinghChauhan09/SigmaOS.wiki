# SigmaOS-driver-manager

**Engine:** `driver_manager`  
**Category:** Drivers & Hardware  
**Language:** rust

Validated device-driver registration, exact PCI matching, and in-memory lifecycle state

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-driver-manager

## API surface

- struct `DeviceDescriptor`
- struct `DeviceDriver`
- struct `DriverManager`
- enum `DriverManagerError`
- enum `DriverStatus`
- fn `detach()`
- fn `driver_count()`
- fn `match_and_attach()`
- fn `new()`
- fn `register_driver()`
- fn `status()`
