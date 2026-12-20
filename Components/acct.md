# SigmaOS-acct

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** rust

Provides process accounting functionality for tracking system usage, including command execution, resource consumption, and user activity.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-acct

## API surface

- struct `ProcessRecord`
- struct `AccountingStatistics`
- struct `AccountingManager`
- fn `new()`
- fn `start_process()`
- fn `update_process()`
- fn `end_process()`
- fn `get_process()`
- fn `get_all_processes()`
- fn `get_processes_by_user()`
- fn `get_processes_by_group()`
- fn `get_top_processes_by_cpu()`
- fn `get_top_processes_by_memory()`
- fn `get_processes_by_command()`
- fn `get_process_duration()`
- fn `get_statistics()`
- fn `clean_old_records()`
- fn `export_data()`
- fn `save_to()`
- fn `load_from()`
- fn `import_data()`
