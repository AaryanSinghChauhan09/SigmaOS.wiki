# SigmaOS-linux-omarchy

**Engine:** `messaging`  
**Category:** Messaging  
**Language:** rust

SigmaOS component SigmaOS-linux-omarchy

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-linux-omarchy

## API surface

- struct `OmarchyShell`
- struct `AudioControl`
- struct `BrightnessControl`
- struct `CaptureEngine`
- struct `Clipboard`
- struct `ThemeManager`
- struct `OmarchyConfig`
- struct `BatteryInfo`
- struct `FontEntry`
- struct `FontManager`
- struct `UpdatePackage`
- struct `UpdateManager`
- struct `DebugLogger`
- struct `AiModel`
- struct `AiCatalog`
- struct `SshTunnel`
- struct `TunnelManager`
- struct `PluginInfo`
- struct `PluginMarketplace`
- struct `SelfHealingEngine`
- enum `Command`
- enum `ThemeAction`
- enum `RestartTarget`
- enum `ShotMode`
- enum `ParseError`
- enum `ShellAction`
- enum `CaptureTarget`
- enum `ThemePreset`
- enum `BatteryStatus`
- enum `LogLevel`
- enum `SystemIssue`
- fn `active_name()`
- fn `active_tunnels()`
- fn `add()`
- fn `add_issue()`
- fn `add_pending()`
- fn `all()`
- fn `apply()`
- fn `apply_all()`
- fn `apply_update()`
- fn `as_str()`
- fn `background_color()`
- fn `build_command()`
- fn `clear()`
- fn `copy()`
- fn `count()`
- fn `cycle_theme()`
- fn `decrease()`
- fn `default_keybinds()`
- fn `effective_volume()`
- fn `entries_at_level()`
- fn `entry_count()`
- fn `find()`
- fn `fix_all()`
- fn `get()`
- fn `has_capture()`
