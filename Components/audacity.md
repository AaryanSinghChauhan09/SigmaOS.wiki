# SigmaOS-audacity

**Engine:** `media_player`  
**Category:** Multimedia  
**Language:** rust

Audacity audio editor integration for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-audacity

## API surface

- struct `AudacityConfig`
- fn `new()`
- fn `with_plugin_path()`
- fn `is_audacity_installed()`
- struct `PluginInfo`
- struct `PresetInfo`
- fn `scan_plugins()`
- fn `scan_presets()`
- fn `discover()`
