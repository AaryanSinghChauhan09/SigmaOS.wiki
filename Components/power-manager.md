# SigmaOS-power-manager

**Engine:** `power_manager`  
**Category:** System Services  
**Language:** rust

Pure Rust policy for lid-close and idle-timeout decisions; delegates hardware actions to integration backends

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-power-manager

## API surface

- struct `PowerManagerConfig`
- enum `LidAction`
- enum `PowerAction`
- fn `action_after_idle_minutes()`
- fn `action_on_lid_close()`
