# SigmaOS-omarchy-process-manager

**Engine:** `process_manager`  
**Category:** Utilities  
**Language:** `rust`

Process Manager for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-process-manager

## API surface

- struct `ProcInfo`
- struct `SignalEvent`
- struct `OmarchyProcessManager`
- enum `ProcState`
- enum `Signal`
- enum `ProcError`
- fn `label()`
- fn `parse()`
- fn `num()`
- fn `name()`
- fn `cpu_pct()`
- fn `mem_pct()`
- fn `new()`
- fn `ingest()`
- fn `clear()`
- fn `get()`
- fn `procs()`
- fn `count()`
- fn `read_proc()`
- fn `totals()`
- fn `list()`
- fn `filter()`
- fn `children_of()`
- fn `tree()`
- fn `signal()`
- fn `drain_signals()`
- fn `pending_signals()`
- fn `set_nice()`
- fn `nice_of()`
- fn `ps_line()`
- fn `status_line()`
