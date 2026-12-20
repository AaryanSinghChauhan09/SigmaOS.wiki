# SigmaOS-aether.nvim

**Engine:** `nvim_distro`  
**Category:** Developer Tools  
**Language:** unknown

Neovim aether plugin for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-aether.nvim

## API surface

- enum `PluginSource`
- enum `LoadType`
- struct `Plugin`
- struct `Theme`
- struct `InstallEvent`
- enum `AetherNvimError`
- struct `AetherNvim`
- fn `new()`
- fn `add_plugin()`
- fn `remove_plugin()`
- fn `get_plugin()`
- fn `list_plugins()`
- fn `plugin_count()`
- fn `add_theme()`
- fn `remove_theme()`
- fn `get_theme()`
- fn `list_themes()`
- fn `theme_count()`
- fn `add_install_event()`
- fn `list_install_events()`
- fn `state_path()`
- fn `save_to()`
- fn `load_from()`
