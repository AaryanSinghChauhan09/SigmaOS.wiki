# SigmaOS-power-manager

**Engine:** `power_manager`  
**Category:** System Services  
**Language:** rust

Pure Rust policy for lid-close and idle-timeout decisions; delegates hardware actions to integration backends

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-power-manager

## API surface

- enum `PowerAction`
- fn `label()`
- fn `destructive()`
- enum `BatteryState`
- struct `Battery`
- enum `PowerError`
- struct `PendingAction`
- struct `SigmaOSPower`
- fn `new()`
- fn `note_activity()`
- fn `idle_for()`
- fn `is_idle()`
- fn `set_idle_timeout()`
- fn `inhibit()`
- fn `uninhibit()`
- fn `inhibitors()`
- fn `set_session_active()`
- fn `request()`
- fn `execute_pending()`
- fn `pending()`
- fn `cancel_pending()`
- fn `battery_line()`
- fn `status_line()`
