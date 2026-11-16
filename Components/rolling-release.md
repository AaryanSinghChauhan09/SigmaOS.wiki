# SigmaOS-rolling-release

**Engine:** `update_manager`  
**Category:** Utilities  
**Language:** shell

Rolling release update planning from repository snapshots, full-plan version preflight, and safe pacnew maintenance

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-rolling-release

## API surface

- struct `Release`
- struct `Event`
- struct `RollingRelease`
- enum `RollingReleaseError`
- fn `add_event()`
- fn `add_release()`
- fn `event_count()`
- fn `get_event()`
- fn `get_release()`
- fn `new()`
- fn `release_count()`
