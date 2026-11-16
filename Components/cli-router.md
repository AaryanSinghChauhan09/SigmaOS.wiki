# SigmaOS-cli-router

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** rust

A Rust command-routing model. CliRouter registers command metadata, resolves routes against arguments, groups and lists commands, and records route conflicts.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-cli-router

## API surface

- struct `CliRouterItem`
- struct `CliRouterConfig`
- struct `CliRouterManager`
- enum `CliRouterError`
- fn `add_config()`
- fn `add_item()`
- fn `config_count()`
- fn `count()`
- fn `get_item()`
- fn `new()`
- fn `set_enabled()`
