# SigmaOS-libinput

**Engine:** `windowing_protocol`  
**Category:** Display  
**Language:** rust

Libinput-style abstraction over evdev for keyboards, mice, touchpads, touchscreens, and tablets

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-libinput

## API surface

- enum `DeviceType`
- fn `as_str()`
- struct `DeviceCapabilities`
- struct `InputDevice`
- fn `new()`
- fn `is_pointer_like()`
- fn `supports_accel()`
- enum `ScrollMethod`
- enum `AccelProfile`
- enum `InputEvent`
- enum `GestureKind`
- struct `InputManager`
- fn `add_device()`
- fn `remove_device()`
- fn `get_device()`
- fn `list_devices()`
- fn `devices_by_type()`
- fn `set_option()`
- fn `remove_option()`
- fn `export_config()`
- fn `save_config()`
- fn `load_config()`
- fn `load_config_file()`
- fn `overrides()`
- fn `discover()`
- fn `has_keyboard()`
- fn `has_pointer()`
- enum `ConfigError`
