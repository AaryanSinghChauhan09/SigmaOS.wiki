# SigmaOS-blueman

**Engine:** `bluetooth`  
**Category:** Drivers & Hardware  
**Language:** rust

Bluetooth manager for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-blueman

## API surface

- struct `AdapterInfo`
- struct `BluetoothDevice`
- fn `is_valid_address()`
- fn `parse_adapter_info()`
- fn `parse_devices()`
- struct `CommandOutput`
- trait `CommandRunner`
- struct `SystemCommandRunner`
- enum `BluetoothError`
- struct `BluetoothManager`
- fn `new()`
- fn `with_runner()`
- fn `adapter_info()`
- fn `known_devices()`
- fn `pair()`
- fn `connect()`
- fn `disconnect()`
- struct `Component`
- fn `manager()`
