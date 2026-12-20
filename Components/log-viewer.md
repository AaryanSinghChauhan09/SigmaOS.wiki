# SigmaOS-log-viewer

**Engine:** `media_player`  
**Category:** Creative  
**Language:** unknown

Log viewer component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-log-viewer

## API surface

- struct `LogEntry`
- enum `LogLevel`
- fn `from_syslog_pri()`
- fn `name()`
- fn `severity()`
- struct `LogFilter`
- fn `matches()`
- fn `glob_match()`
- fn `parse_syslog()`
- struct `LogViewer`
- fn `new()`
- fn `ingest_lines()`
- fn `load_file()`
- fn `query()`
- fn `count()`
- fn `sorted()`
- fn `stats()`
- fn `time_range()`
- fn `since()`
- fn `render()`
- struct `ViewerState`
