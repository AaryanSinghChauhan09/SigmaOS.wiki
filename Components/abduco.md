# SigmaOS-abduco

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** rust

This repository is currently a minimal no_std component identity scaffold. Its library exposes a Component whose name is SigmaOS-abduco.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-abduco

## API surface

- struct `SessionManagerOptions`
- struct `SessionStatistics`
- struct `SessionManager`
- struct `Options`
- struct `Session`
- struct `Model`
- enum `Mode`
- enum `SessionState`
- enum `SessionType`
- fn `attach()`
- fn `attach_session()`
- fn `cleanup_dead_sessions()`
- fn `cleanup_timed_out_sessions()`
- fn `detach()`
- fn `detach_session()`
- fn `export_data()`
- fn `get_duration()`
- fn `get_env()`
- fn `get_session()`
- fn `get_session_mut()`
- fn `get_statistics()`
- fn `import_data()`
- fn `is_active()`
- fn `is_attached()`
- fn `kill()`
- fn `kill_session()`
- fn `list()`
- fn `list_attached_sessions()`
- fn `list_running_sessions()`
- fn `list_sessions()`
- fn `new()`
- fn `remove_session()`
- fn `set_env()`
- fn `set_session_env()`
