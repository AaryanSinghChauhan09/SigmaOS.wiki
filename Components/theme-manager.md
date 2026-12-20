# SigmaOS-theme-manager

**Engine:** `theme_engine`  
**Category:** Desktop/UI  
**Language:** unknown

Theme manager component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-theme-manager

## API surface

- enum `ThemeError`
- enum `ThemeType`
- struct `Theme`
- struct `AppTheme`
- struct `ThemeManager`
- fn `new()`
- fn `save()`
- fn `add_theme()`
- fn `remove_theme()`
- fn `set_active()`
- fn `get_theme()`
- fn `themes_by_type()`
- fn `enabled_themes()`
- fn `set_app_theme()`
- fn `get_app_theme()`
- enum `ThemeState`
- fn `set_state()`
- fn `set_path()`
- fn `set_preview_image()`
- fn `is_installed()`
- fn `is_partially_installed()`
- struct `SigmaThemeInstaller`
- fn `start()`
- fn `stop()`
- fn `is_running()`
- fn `list_themes()`
- fn `list_themes_by_type()`
- fn `list_installed_themes()`
- fn `list_themes_by_type_and_state()`
- fn `install_theme()`
- fn `uninstall_theme()`
- fn `set_partially_installed()`
- fn `search_themes()`
- fn `theme_count()`
- fn `installed_count()`
- fn `init_sigmathemeinstaller()`
- fn `get_sigmathemeinstaller()`
