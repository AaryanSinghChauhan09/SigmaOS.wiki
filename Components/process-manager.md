# SigmaOS-process-manager

**Engine:** `sysadmin`  
**Category:** System Services  
**Language:** unknown

Process manager component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-process-manager

## API surface

- enum `RestartPolicy`
- enum `ProcessState`
- struct `ProcessSpec`
- struct `ProcessRecord`
- enum `PmError`
- struct `ProcessManager`
- fn `new()`
- fn `register()`
- fn `start()`
- fn `report_exit()`
- fn `state()`
- fn `restart_count()`
- fn `records()`
- fn `restore()`
