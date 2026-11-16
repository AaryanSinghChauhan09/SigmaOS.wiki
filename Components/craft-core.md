# SigmaOS-craft-core

**Engine:** `craft_core`  
**Category:** Creative & Design  
**Language:** rust

Shared creative project manifests, path-safe asset metadata, and format plugin registry

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-craft-core

## API surface

- struct `ProjectAsset`
- struct `ProjectManifest`
- struct `ProjectFormatRegistry`
- struct `Config`
- struct `State`
- struct `Supervisor`
- enum `ProjectError`
- trait `ProjectFormatPlugin`
- fn `add_asset()`
- fn `application_id()`
- fn `assets()`
- fn `byte_len()`
- fn `export()`
- fn `format_version()`
- fn `id()`
- fn `import()`
- fn `initialize()`
- fn `is_healthy()`
- fn `media_type()`
- fn `new()`
- fn `plugin_count()`
- fn `register()`
- fn `relative_path()`
- fn `title()`
- fn `validate()`
