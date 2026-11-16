# SigmaOS-blueman

**Engine:** `bluetooth`  
**Category:** Drivers & Hardware  
**Language:** rust

Bluetooth manager for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-blueman

## API surface

- struct `AdapterInfo`
- struct `BluetoothDevice`
- struct `CommandOutput`
- struct `SystemCommandRunner`
- struct `BluetoothManager`
- struct `Component`
- enum `BluetoothError`
- trait `CommandRunner`
- fn `adapter_info()`
- fn `connect()`
- fn `disconnect()`
- fn `is_valid_address()`
- fn `known_devices()`
- fn `manager()`
- fn `new()`
- fn `pair()`
- fn `parse_adapter_info()`
- fn `parse_devices()`
- fn `with_runner()`
