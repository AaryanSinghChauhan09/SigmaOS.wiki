# SigmaOS-sosreport

**Engine:** `diagnostics`  
**Category:** Diagnostics  
**Language:** rust

sosreport: system diagnostic report collection

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-sosreport

## API surface

- enum `SosError`
- struct `PluginData`
- trait `SosPlugin`
- struct `OsInfoPlugin`
- struct `KernelPlugin`
- struct `HardwarePlugin`
- struct `NetworkPlugin`
- struct `ServicesPlugin`
- struct `LogsPlugin`
- struct `PackagesPlugin`
- struct `ConfigFilesPlugin`
- struct `SosReport`
- fn `new()`
- fn `register_plugin()`
- fn `collect()`
- fn `stage()`
- fn `archive()`
- fn `cleanup()`
- fn `run()`
- fn `list_plugins()`
- struct `CliOptions`
