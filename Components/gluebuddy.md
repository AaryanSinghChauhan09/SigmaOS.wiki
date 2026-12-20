# SigmaOS-gluebuddy

**Engine:** `database`  
**Category:** Databases  
**Language:** rust

SigmaOS gluebuddy component (Arch Linux inspired) (upstream: archlinux/gluebuddy)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-gluebuddy

## API surface

- enum `GluebuddyError`
- struct `State`
- fn `start()`
- fn `stop()`
- struct `WatcherReport`
- struct `GlueBuddy`
- fn `new()`
- fn `register()`
- fn `len()`
- fn `is_empty()`
- fn `state()`
- fn `state_mut()`
- fn `run_all()`
- fn `run_and_summarize()`
- struct `AlwaysOk`
- struct `AlwaysFail`
- enum `Severity`
- struct `CheckResult`
- fn `pass()`
- fn `fail()`
- trait `Condition`
- struct `BuddyState`
- fn `record()`
- fn `failures()`
