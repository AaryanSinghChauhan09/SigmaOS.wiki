# SigmaOS-omarchy-session-manager

**Engine:** `session_manager`  
**Category:** System Services  
**Language:** `rust`

Session Manager for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-session-manager

## API surface

- struct `Session`
- struct `OmarchySessionManager`
- enum `SessionState`
- enum `SessionType`
- enum `SessionError`
- fn `label()`
- fn `is_greeter()`
- fn `new()`
- fn `ensure_seat()`
- fn `open()`
- fn `activate()`
- fn `set_active()`
- fn `lock()`
- fn `unlock()`
- fn `is_locked()`
- fn `switch_user()`
- fn `terminate()`
- fn `lock_user()`
- fn `session()`
- fn `sessions()`
- fn `active_session()`
- fn `sessions_for()`
- fn `locked_sessions()`
- fn `seat_sessions()`
- fn `who()`
- fn `session_line()`
- fn `save_to()`
- fn `load_from()`
- fn `state_path()`
- fn `status_line()`
