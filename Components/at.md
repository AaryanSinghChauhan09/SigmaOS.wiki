# SigmaOS-at

**Engine:** `system_tool`  
**Category:** System Utilities  
**Language:** rust

Manages assistive-technology settings: screen-reader speech (rate/pitch/volume), screen magnifier zoom, high-contrast and colorblind display filters, sticky/repeat/bounce keys, reduced motion, keyboard navigation. Renders AT-SPI/GSettings-style config. JSON persistence.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-at

## API surface

- enum `ColorblindFilter`
- fn `label()`
- fn `parse()`
- struct `AccessibilitySettings`
- enum `AtError`
- struct `AtProfile`
- struct `SigmaOSAccessibility`
- fn `new()`
- fn `profile()`
- fn `profiles()`
- fn `apply_profile()`
- fn `set()`
- fn `toggle()`
- fn `active_count()`
- fn `render_config()`
- fn `render_env()`
- fn `save_to()`
- fn `load_from()`
- fn `state_path()`
- fn `status_line()`
