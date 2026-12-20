# SigmaOS-remmina-plugins

**Engine:** `remote_desktop`  
**Category:** Remote Access  
**Language:** rust

Plugin registry: name-keyed plugins behind a trait object, fail-fast duplicate/missing.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-remmina-plugins

## API surface

- enum `PluginError`
- trait `Plugin`
- struct `PluginRegistry`
- fn `new()`
- fn `register()`
- fn `run()`
- fn `names()`
- fn `len()`
- fn `is_empty()`
- struct `CommandPlugin`
- fn `load_dir()`
- struct `Component`
- fn `name()`
