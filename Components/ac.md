# SigmaOS-ac

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** rust

This crate is currently an empty no_std library scaffold. No ac command or other component behavior is implemented; the existing test only checks basic arithmetic.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-ac

## API surface

- struct `AccountingRecord`
- struct `AccountingStatistics`
- struct `AccountingManager`
- struct `BillingReport`
- fn `clean_old_records()`
- fn `end_process()`
- fn `export_data()`
- fn `generate_billing_report()`
- fn `get_all_processes()`
- fn `get_process()`
- fn `get_process_billing()`
- fn `get_process_duration()`
- fn `get_processes_by_command()`
- fn `get_processes_by_group()`
- fn `get_processes_by_user()`
- fn `get_processes_by_working_dir()`
- fn `get_statistics()`
- fn `get_top_processes_by_cpu()`
- fn `get_top_processes_by_memory()`
- fn `import_data()`
- fn `new()`
- fn `set_billing_rate()`
- fn `start_process()`
- fn `update_process()`
