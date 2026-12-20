# SigmaOS-system-logger

**Engine:** `logger`  
**Category:** Utilities  
**Language:** c

System logger for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-system-logger

## API surface

- enum `LogError`
- enum `LogLevel`
- fn `as_str()`
- fn `from_str()`
- enum `LogCategory`
- struct `LogEntry`
- fn `new()`
- fn `add_metadata()`
- fn `get_metadata()`
- fn `format()`
- struct `LogFileConfig`
- fn `set_max_size()`
- fn `set_max_files()`
- fn `enable_compression()`
- fn `disable_compression()`
- fn `enable()`
- fn `disable()`
- struct `LogConfig`
- fn `set_min_level()`
- fn `add_category()`
- fn `remove_category()`
- fn `add_log_file()`
- fn `remove_log_file()`
- fn `get_log_file()`
- fn `add_entry()`
- fn `list_entries()`
- fn `list_entries_by_level()`
- fn `list_entries_by_category()`
- fn `list_entries_by_source()`
- fn `search_entries()`
- fn `clear_entries()`
- fn `to_json()`
- fn `from_json()`
- struct `SystemLogger`
- fn `save()`
- fn `log()`
- fn `debug()`
- fn `info()`
- fn `warn()`
- fn `error()`
