# SigmaOS-omarchy-recovery-tool

**Engine:** `recovery`  
**Category:** Utilities  
**Language:** `rust`

Recovery Tool for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-recovery-tool

## API surface

- struct `Step`
- struct `ConfigSnapshot`
- struct `HostBackend`
- struct `MemBackend`
- struct `OmarchyRecoveryTool`
- enum `Profile`
- enum `StepStatus`
- enum `RecoveryError`
- trait `RecoveryBackend`
- fn `as_str()`
- fn `parse()`
- fn `capabilities()`
- fn `new()`
- fn `put()`
- fn `get()`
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
