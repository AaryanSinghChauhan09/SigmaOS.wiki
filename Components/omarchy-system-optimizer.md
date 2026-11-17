# SigmaOS-omarchy-system-optimizer

**Engine:** `system_optimizer`  
**Category:** System Services  
**Language:** `rust`

System Optimizer for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-system-optimizer

## API surface

- struct `Tunable`
- struct `AppliedValue`
- struct `HostBackend`
- struct `FakeBackend`
- struct `Profile`
- struct `OmarchySystemOptimizer`
- enum `OptError`
- trait `SysctlBackend`
- fn `new()`
- fn `set()`
- fn `add_profile()`
- fn `remove_profile()`
- fn `validate()`
- fn `apply_profile()`
- fn `rollback()`
- fn `diff()`
- fn `tunable()`
- fn `profiles()`
- fn `status_line()`
- fn `save()`
- fn `load()`
- fn `default_path()`
