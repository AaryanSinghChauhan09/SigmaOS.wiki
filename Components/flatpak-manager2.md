# SigmaOS-flatpak-manager2

**Engine:** `Rust`  
**Category:** System  
**Language:** 

Flatpak package-management model — apps, runtimes, repos plus backend dispatch

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-flatpak-manager2

## API surface

- enum `FlatpakType`
- enum `FlatpakState`
- struct `Flatpak`
- fn `new()`
- fn `set_state()`
- fn `set_size()`
- fn `is_installed()`
- fn `has_update()`
- struct `FlatpakRemote`
- fn `enable()`
- fn `disable()`
- fn `is_enabled()`
- struct `SigmaFlatpak`
- fn `start()`
- fn `stop()`
- fn `is_running()`
- fn `add_flatpak()`
- fn `remove_flatpak()`
- fn `get_flatpak()`
- fn `list_flatpaks()`
- fn `list_flatpaks_by_type()`
- fn `list_installed_flatpaks()`
- fn `install_flatpak()`
- fn `remove_installed_flatpak()`
- fn `update_flatpak()`
- fn `add_remote()`
- fn `remove_remote()`
- fn `get_remote()`
- fn `list_remotes()`
- fn `list_enabled_remotes()`
- fn `flatpak_count()`
- fn `remote_count()`
- fn `init_sigmaflatpak()`
- fn `get_sigmaflatpak()`
- fn `find_backend()`
- fn `run_backend()`
