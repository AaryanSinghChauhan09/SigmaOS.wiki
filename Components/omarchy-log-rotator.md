# SigmaOS-omarchy-log-rotator

**Engine:** `log_rotator`  
**Category:** Utilities  
**Language:** c

Log Rotator for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-log-rotator

## API surface

- struct `RotatePolicy`
- struct `HostFs`
- struct `FakeFs`
- struct `LogRotator`
- struct `RotateReport`
- enum `RotateWhen`
- enum `RotateMode`
- enum `RotateError`
- trait `LogFs`
- fn `new()`
- fn `validate()`
- fn `add_policy()`
- fn `remove_policy()`
- fn `should_rotate()`
- fn `run()`
- fn `prune_old()`
- fn `render_config()`
- fn `save()`
- fn `load()`
- fn `default_path()`
