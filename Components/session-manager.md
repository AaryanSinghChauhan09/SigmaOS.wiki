# SigmaOS-session-manager

**Engine:** `session_manager`  
**Category:** System Services  
**Language:** shell

XDG session manager (start/stop/save sessions)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-session-manager

## API surface

- enum `ComponentError`
- enum `SessionType`
- struct `Session`
- struct `SigmaSessionManager`
- fn `new()`
- fn `add_session()`
- fn `get_sessions()`
- fn `get_active_session()`
- fn `set_active_session()`
- struct `Service`
- fn `start()`
- fn `stop()`
- fn `is_running()`
- struct `Color`
- fn `rgb()`
- fn `to_hex()`
- struct `ColorPalette`
- struct `Theme`
- fn `set_palette()`
- fn `set_property()`
- fn `get_property()`
- struct `ThemeManager`
- fn `add_theme()`
- fn `set_current_theme()`
- fn `get_current_theme()`
- struct `Rect`
- fn `contains()`
- enum `WindowState`
- enum `WindowType`
- struct `Window`
- fn `set_state()`
- fn `focus()`
- fn `unfocus()`
- struct `WindowManager`
- fn `create_window()`
- fn `focus_window()`
- fn `get_window()`
- fn `close_window()`
- enum `SessionState`
- struct `UserSession`
