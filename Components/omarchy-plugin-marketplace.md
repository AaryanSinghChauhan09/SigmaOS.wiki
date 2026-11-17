# SigmaOS-omarchy-plugin-marketplace

**Engine:** `theme_marketplace`  
**Category:** Desktop/UI  
**Language:** unknown

Omarchy plugin marketplace component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-plugin-marketplace

## API surface

- struct `CatalogEntry`
- struct `InstalledEntry`
- struct `HostBackend`
- struct `FakeBackend`
- struct `OmarchyPluginMarketplace`
- enum `MarketError`
- trait `MarketBackend`
- fn `new()`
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
