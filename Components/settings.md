# SigmaOS-settings

**Engine:** `settings`  
**Category:** Desktop/UI  
**Language:** rust

System settings UI for SigmaOS with panels for display, sound, network, privacy, and accessibility

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-settings

## API surface

- enum `ComponentError`
- struct `WifiNetwork`
- enum `ConnectionState`
- struct `NetworkPanel`
- fn `scan()`
- fn `connect()`
- fn `disconnect()`
- enum `ServiceStatus`
- struct `Service`
- fn `new()`
- fn `start()`
- fn `stop()`
- fn `is_running()`
- fn `config()`
- enum `SettingsCategory`
- struct `DisplaySettings`
- struct `SoundSettings`
- struct `SettingsManager`
- fn `set_brightness()`
- fn `set_volume()`
- fn `toggle_mute()`
- fn `toggle_dark_mode()`
- enum `Orientation`
- struct `DisplaySettingsPanel`
- struct `AudioDevice`
- struct `SoundPanel`
- fn `add_output_device()`
- fn `set_default_output()`
- trait `Component`
- struct `SettingsComponent`
- enum `SettingsError`
- struct `SettingsStore`
- fn `set()`
- fn `get()`
- trait `SettingsPanel`
- enum `SettingValue`
- fn `as_string()`
- fn `as_integer()`
- fn `as_boolean()`
- fn `as_float()`
