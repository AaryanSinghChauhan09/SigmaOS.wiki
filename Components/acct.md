# SigmaOS-acct

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** rust

This crate is currently an empty no_std library scaffold. It contains no account database, user/group management, or acct command implementation. The existing test module only checks basic Rust arithmetic and does not validate account functionality.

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
