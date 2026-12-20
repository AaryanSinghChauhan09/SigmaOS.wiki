# SigmaOS-logging

**Engine:** `logging`  
**Category:** System Services  
**Language:** rust

SigmaOS logging: RFC3164 syslog parser, kernel dmesg ring buffer, in-memory log manager

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-logging

## API surface

- enum `KernelLogLevel`
- fn `prefix()`
- struct `KernelLogRecord`
- struct `DmesgRingBuffer`
- fn `new()`
- fn `log()`
- fn `read_all()`
- fn `read_filtered()`
- fn `format_record()`
- fn `console_level()`
- fn `set_console_level()`
- fn `is_console_visible()`
- fn `clear()`
- fn `count()`
- enum `LogLevel`
- fn `from_u8()`
- fn `to_u8()`
- fn `to_string()`
- enum `LogFacility`
- struct `LogEntry`
- fn `from_name()`
- struct `SyslogManager`
- fn `initialize()`
- fn `set_log_level()`
- fn `set_log_facility()`
- fn `add_rule()`
- fn `get_entries_by_level()`
- fn `get_entries_by_facility()`
- fn `get_recent_entries()`
- fn `clear_entries()`
- fn `save_logs()`
- fn `load_logs()`
- struct `LogRule`
- enum `LogAction`
- enum `SyslogError`
- enum `ComponentError`
- struct `Component`
- fn `init()`
- fn `is_ready()`
- fn `run()`
