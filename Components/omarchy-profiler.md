# SigmaOS-omarchy-profiler

**Engine:** `profiler`  
**Category:** Utilities  
**Language:** `rust`

Profiler for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-profiler

## API surface

- struct `ProcSample`
- struct `ProcStats`
- struct `Profile`
- struct `HostBackend`
- struct `FakeBackend`
- struct `OmarchyProfiler`
- enum `ProfError`
- trait `ProcBackend`
- fn `top_cpu()`
- fn `hot()`
- fn `uninterruptible()`
- fn `new()`
- fn `push_sample()`
- fn `profile_live()`
- fn `profile_samples()`
- fn `report()`
