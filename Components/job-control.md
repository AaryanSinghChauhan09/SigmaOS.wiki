# SigmaOS-job-control

**Engine:** `common_lib`  
**Category:** System  
**Language:** rust

POSIX job-control table: fg/bg/stopped jobs and signals for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-job-control

## API surface

- struct `Job`
- struct `Event`
- struct `JobControl`
- enum `JobControlError`
- fn `add_event()`
- fn `add_job()`
- fn `event_count()`
- fn `get_event()`
- fn `get_job()`
- fn `job_count()`
- fn `new()`
