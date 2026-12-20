# SigmaOS-task-manager

**Engine:** `sysadmin`  
**Category:** System Services  
**Language:** unknown

Task manager component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-task-manager

## API surface

- enum `TaskProcessState`
- fn `from_name()`
- fn `as_str()`
- struct `TaskProcessEntry`
- fn `new()`
- fn `set_state()`
- fn `set_cpu()`
- fn `set_memory()`
- struct `ProcessTaskManager`
- fn `add_process()`
- fn `get_process()`
- fn `list_processes()`
- fn `list_by_state()`
- fn `list_by_user()`
- fn `search()`
- fn `terminate()`
- fn `kill()`
- fn `get_process_count()`
- fn `get_total_cpu()`
- fn `get_total_memory()`
- fn `get_statistics()`
- struct `ProcessTaskStatistics`
- enum `RegistryError`
- struct `Registry`
- fn `register()`
- fn `get()`
- fn `remove()`
- fn `len()`
- fn `is_empty()`
- fn `entries()`
- fn `save_to()`
- fn `load_from()`
- struct `Component`
- fn `name()`
- enum `TaskManagerError`
- struct `Config`
- fn `process()`
- struct `Task`
- struct `Service`
- fn `is_running()`
