# SigmaOS-craft-core

**Engine:** `craft_core`  
**Category:** Creative & Design  
**Language:** rust

Shared creative project manifests, path-safe asset metadata, and format plugin registry

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-craft-core

## API surface

- struct `State`
- fn `start()`
- fn `stop()`
- struct `ProjectAsset`
- fn `new()`
- fn `id()`
- fn `relative_path()`
- fn `media_type()`
- fn `byte_len()`
- struct `ProjectManifest`
- fn `format_version()`
- fn `title()`
- fn `application_id()`
- fn `assets()`
- fn `add_asset()`
- fn `validate()`
- trait `ProjectFormatPlugin`
- struct `ProjectFormatRegistry`
- fn `register()`
- fn `import()`
- fn `export()`
- fn `plugin_count()`
- enum `ProjectError`
- struct `Config`
- struct `Supervisor`
- fn `initialize()`
- fn `is_healthy()`
