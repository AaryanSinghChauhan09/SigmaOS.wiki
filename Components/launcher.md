# SigmaOS-launcher

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** rust

SigmaOS application launcher and quick access

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-launcher

## API surface

- enum `ComponentError`
- enum `ServiceStatus`
- struct `Service`
- fn `new()`
- fn `start()`
- fn `stop()`
- fn `is_running()`
- struct `AppEntry`
- fn `matches()`
- struct `AppCatalog`
- fn `add()`
- fn `search()`
- fn `count()`
- trait `Component`
- struct `LauncherComponent`
- struct `Config`
- fn `validate()`
- fn `from_file()`
- fn `to_file()`
- fn `matches_query()`
- fn `fuzzy_score()`
- struct `SearchResult`
- enum `MatchType`
- struct `Command`
- enum `CommandAction`
- struct `AppLauncher`
- fn `register_app()`
- fn `unregister_app()`
- fn `register_command()`
- fn `get_recent_apps()`
- fn `get_pinned_apps()`
- fn `get_suggested_apps()`
- fn `launch_app()`
- fn `pin_app()`
- fn `unpin_app()`
- fn `search_commands()`
- enum `LauncherError`
- fn `init_default_apps()`
