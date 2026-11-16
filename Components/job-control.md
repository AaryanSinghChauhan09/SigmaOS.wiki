# SigmaOS-job-control

**Engine:** `common_lib`  
**Category:** System  
**Language:** rust

POSIX job-control table: fg/bg/stopped jobs and signals for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-job-control

## API surface

- struct `Job`
- struct `JobTable`
- enum `JobSignal`
- enum `JobState`
- enum `JobError`
- fn `active_count()`
- fn `add()`
- fn `background_job()`
- fn `foreground()`
- fn `foreground_job()`
- fn `get()`
- fn `hangup_all()`
- fn `is_active()`
- fn `list()`
- fn `new()`
- fn `number()`
- fn `reap()`
- fn `resume_signal()`
- fn `stop_foreground()`
- fn `termination_signals()`
