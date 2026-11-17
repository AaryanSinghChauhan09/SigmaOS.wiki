# SigmaOS-omarchy-log-viewer

**Engine:** `log_viewer`  
**Category:** Utilities  
**Language:** c

Log Viewer for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-log-viewer

## API surface

- struct `LogEntry`
- struct `LogFilter`
- struct `LogViewer`
- struct `ViewerState`
- enum `LogLevel`
- fn `from_syslog_pri()`
- fn `name()`
- fn `severity()`
- fn `matches()`
- fn `glob_match()`
- fn `parse_syslog()`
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
