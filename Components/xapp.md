# SigmaOS-xapp

**Engine:** `xapp_lib`  
**Category:** Developer Tools  
**Language:** shell

XApp shared library (GTK widgets & helpers)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-xapp

## API surface

- struct `AppConfig`
- struct `AppInfo`
- struct `XApp`
- struct `HeaderBarButton`
- struct `HeaderBar`
- struct `ManagerOptions`
- struct `ManagerStatistics`
- struct `XappManager`
- struct `ManagerExport`
- struct `Options`
- struct `PrefsPage`
- struct `PrefsGroup`
- struct `PrefsRow`
- struct `PrefsWindow`
- struct `Setting`
- struct `Settings`
- struct `WindowConfig`
- struct `AppWindow`
- enum `AppState`
- enum `HeaderBarStyle`
- enum `Mode`
- enum `SettingKind`
- enum `SettingValue`
- enum `WindowState`
- enum `WindowKind`
- fn `add_app_category()`
- fn `add_button()`
- fn `add_category()`
- fn `add_group()`
- fn `add_page()`
- fn `add_row()`
- fn `clear()`
- fn `clear_buttons()`
- fn `clear_groups()`
- fn `clear_pages()`
- fn `clear_rows()`
- fn `clear_settings()`
- fn `create_prefs()`
- fn `create_window()`
- fn `export_data()`
- fn `fullscreen()`
- fn `fullscreen_window()`
- fn `get()`
- fn `get_age_seconds()`
- fn `get_app()`
- fn `get_app_mut()`
- fn `get_apps_by_state()`
- fn `get_bool()`
- fn `get_button()`
- fn `get_button_count()`
