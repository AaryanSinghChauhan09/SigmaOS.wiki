# SigmaOS-recovery

**Engine:** `meta_concept`  
**Category:** Documentation  
**Language:** rust

No GitHub description is set; component scope remains unclassified.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-recovery

## API surface

- enum `Profile`
- fn `as_str()`
- fn `parse()`
- fn `capabilities()`
- enum `StepStatus`
- struct `Step`
- struct `ConfigSnapshot`
- enum `RecoveryError`
- trait `RecoveryBackend`
- struct `HostBackend`
- struct `MemBackend`
- fn `new()`
- fn `put()`
- fn `get()`
- struct `SigmaOSRecoveryTool`
- fn `set_profile()`
- fn `profile()`
- fn `add_step()`
- fn `step()`
- fn `steps()`
- fn `mark_step()`
- fn `checklist()`
- fn `progress()`
- fn `snapshot()`
- fn `restore()`
- fn `restore_all()`
- fn `snapshots()`
- fn `enter_recovery()`
- fn `status_line()`
- fn `save()`
- fn `load()`
- fn `default_path()`
- fn `default_store()`
