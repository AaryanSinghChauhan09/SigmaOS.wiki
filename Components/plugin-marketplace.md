# SigmaOS-plugin-marketplace

**Engine:** `plugin_marketplace`  
**Category:** Desktop/UI  
**Language:** shell

Applet/desklet/extension marketplace

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-plugin-marketplace

## API surface

- struct `CatalogEntry`
- struct `InstalledEntry`
- enum `MarketError`
- trait `MarketBackend`
- struct `HostBackend`
- struct `FakeBackend`
- fn `new()`
- struct `SigmaOSPluginMarketplace`
- fn `add_entry()`
- fn `search()`
- fn `browse()`
- fn `entry()`
- fn `install()`
- fn `uninstall()`
- fn `updates_available()`
- fn `update_all()`
- fn `installed()`
- fn `stats()`
- fn `status_line()`
- fn `save()`
- fn `load()`
- fn `default_path()`
