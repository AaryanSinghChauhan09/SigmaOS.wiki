# SigmaOS-display-manager

**Engine:** `greeter`  
**Category:** Desktop/UI  
**Language:** shell

Display manager & login greeter launcher

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-display-manager

## API surface

- enum `DisplayError`
- enum `SessionType`
- enum `SessionStatus`
- struct `DisplaySession`
- fn `new()`
- fn `set_desktop_environment()`
- fn `set_status()`
- fn `is_active()`
- struct `DisplayConfig`
- fn `add_session()`
- fn `remove_session()`
- fn `get_session()`
- fn `get_session_mut()`
- fn `list_sessions()`
- fn `list_active_sessions()`
- fn `set_default_session()`
- fn `set_autologin_user()`
- fn `clear_autologin_user()`
- fn `get_autologin_user()`
- fn `to_json()`
- fn `from_json()`
- struct `GreeterConfig`
- fn `set_theme()`
- fn `set_background()`
- fn `set_show_user_list()`
- fn `set_allow_user_switching()`
- struct `DisplayManager`
- fn `save()`
- fn `configure_greeter()`
- fn `start_session()`
- fn `stop_session()`
