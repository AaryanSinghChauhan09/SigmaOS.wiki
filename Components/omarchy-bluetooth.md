# SigmaOS-omarchy-bluetooth

**Engine:** `bluetooth_manager`  
**Category:** Drivers & Hardware  
**Language:** `rust`

Bluetooth manager for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-bluetooth

## API surface

- struct `BluetoothDevice`
- struct `Adapter`
- struct `OmarchyBluetooth`
- enum `DeviceKind`
- enum `DeviceState`
- enum `BluetoothError`
- fn `label()`
- fn `new()`
- fn `display_name()`
- fn `power()`
- fn `set_discoverable()`
- fn `discover()`
- fn `device()`
- fn `devices()`
- fn `paired()`
- fn `pair()`
- fn `bond()`
- fn `connect()`
- fn `disconnect()`
- fn `trust()`
- fn `remove()`
- fn `save_to()`
- fn `load_from()`
- fn `state_path()`
- fn `status_line()`
- fn `device_line()`
