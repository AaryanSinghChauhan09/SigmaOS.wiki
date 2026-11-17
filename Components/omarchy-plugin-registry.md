# SigmaOS-omarchy-plugin-registry

**Engine:** `try_live`  
**Category:** Utilities  
**Language:** unknown

Omarchy plugin registry component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-plugin-registry

## API surface

- struct `Version`
- struct `Manifest`
- struct `Installed`
- struct `HostBackend`
- struct `FakeBackend`
- struct `OmarchyPluginRegistry`
- enum `Req`
- enum `PluginError`
- trait `PluginBackend`
- fn `parse()`
- fn `as_str()`
- fn `matches()`
- fn `new()`
- fn `add()`
- fn `validate()`
- fn `install()`
- fn `install_from()`
- fn `uninstall()`
- fn `set_enabled()`
- fn `recompute_order()`
- fn `dependents()`
- fn `conflicts_with()`
- fn `enabled_in_order()`
- fn `stats()`
- fn `status_line()`
- fn `save()`
- fn `load()`
- fn `default_path()`
