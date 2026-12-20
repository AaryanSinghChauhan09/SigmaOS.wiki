# SigmaOS-update

**Engine:** `update_checker`  
**Category:** Package Management  
**Language:** shell

Update notifier & apply (apt backend)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-update

## API surface

- enum `Channel`
- fn `label()`
- enum `UpdateKind`
- struct `AvailableUpdate`
- enum `UpdateState`
- struct `AppliedUpdate`
- enum `UpdateError`
- struct `SigmaOSUpdate`
- fn `new()`
- fn `offer()`
- fn `available()`
- fn `for_channel()`
- fn `check()`
- fn `apply()`
- fn `apply_all()`
- fn `rollback()`
- fn `needs_reboot()`
- fn `status_line()`
- fn `applied()`
