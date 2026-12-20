# SigmaOS-rt-scheduler

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

rt scheduler component

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-rt-scheduler

## API surface

- enum `Policy`
- fn `parse()`
- fn `is_rt()`
- fn `label()`
- struct `SchedInfo`
- fn `parse_sched()`
- fn `parse_chrt()`
- fn `scan_procs()`
- fn `rt_processes()`
- fn `rt_bandwidth_ok()`
