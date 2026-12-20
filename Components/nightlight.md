# SigmaOS-nightlight

**Engine:** `nightlight`  
**Category:** Desktop/UI  
**Language:** rust

SigmaOS night light and blue-light filter

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-nightlight

## API surface

- enum `Backend`
- fn `name()`
- fn `detect_backend()`
- fn `kelvin_to_rgb()`
- fn `gamma_string()`
- fn `connected_outputs()`
- fn `current_gamma()`
- fn `current_kelvin()`
- fn `set_temperature()`
- fn `reset()`
- enum `DesktopError`
- struct `Keybind`
- struct `DesktopConfig`
- fn `new()`
- fn `general()`
- fn `monitor()`
- fn `bind()`
- fn `keybind()`
- fn `exec_once()`
- fn `render()`
- struct `Component`
- struct `ColorTemperature`
- fn `daylight()`
- fn `night()`
- fn `is_warm()`
- fn `is_cool()`
- fn `opposite()`
- struct `NightlightSchedule`
- fn `with_time()`
- fn `with_temperature()`
- fn `with_enabled()`
- fn `validate()`
- fn `is_active_at()`
- struct `NightlightManager`
- fn `toggle()`
- fn `enable()`
- fn `disable()`
- fn `get_temperature()`
- fn `is_enabled()`
- fn `set_schedule()`
