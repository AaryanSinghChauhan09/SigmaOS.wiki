# Logging System Component

## Overview

The SigmaOS Logging System provides comprehensive logging and monitoring capabilities inspired by Arch Linux's systemd journal and rsyslog. It supports multiple log levels, structured logging, and log rotation while maintaining simplicity and performance.

## Architecture

### Design Principles

- **Performance**: Low overhead logging for production use
- **Structured Logging**: Support for structured log data
- **Multiple Destinations**: Log to files, syslog, and other destinations
- **Log Rotation**: Automatic log rotation and compression
- **Filtering**: Flexible log filtering and routing
- **Debugging**: Comprehensive debugging information

### Logging System Architecture

```
┌─────────────────────────────────────┐
│         Logging Applications        │
├─────────────────────────────────────┤
│         Logging Interface           │
├─────────────────────────────────────┤
│         Logging Manager             │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ │
│  │  Logger │ │  Filter │ │  Sink   │ │
│  │         │ │         │ │         │ │
│  └─────────┘ └─────────┘ └─────────┘ │
├─────────────────────────────────────┤
│         Log Destinations            │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ │
│  │   File  │ │  Syslog │ │  Console│ │
│  │         │ │         │ │         │ │
│  └─────────┘ └─────────┘ └─────────┘ │
├─────────────────────────────────────┤
│         Log Storage                 │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ │
│  │  Local  │ │  Remote │ │   Cloud │ │
│  │  Files  │ │  Syslog │ │   Logs  │ │
│  └─────────┘ └─────────┘ └─────────┘ │
└─────────────────────────────────────┘
```

## API Reference

### Logging Manager

```rust
/// Logging manager
pub struct LoggingManager {
    pub loggers: HashMap<String, Logger>,
    pub sinks: HashMap<String, Box<dyn LogSink>>,
    pub filters: Vec<LogFilter>,
    pub levels: HashMap<String, LogLevel>,
    pub config: LoggingConfig,
}

/// Create logging manager
pub fn new(config: LoggingConfig) -> Result<LoggingManager, Error>

/// Initialize logging manager
pub fn initialize(&mut self) -> Result<(), Error>

/// Create logger
pub fn create_logger(&mut self, name: &str, level: LogLevel) -> Result<Logger, Error>

/// Get logger
pub fn get_logger(&self, name: &str) -> Option<&Logger>

/// Add log sink
pub fn add_sink(&mut self, name: String, sink: Box<dyn LogSink>) -> Result<(), Error>

/// Remove log sink
pub fn remove_sink(&mut self, name: &str) -> Result<(), Error>

/// Add log filter
pub fn add_filter(&mut self, filter: LogFilter) -> Result<(), Error>

/// Remove log filter
pub fn remove_filter(&mut self, filter_name: &str) -> Result<(), Error>

/// Set log level
pub fn set_log_level(&mut self, logger_name: &str, level: LogLevel) -> Result<(), Error>

/// Get log level
pub fn get_log_level(&self, logger_name: &str) -> Option<LogLevel>
```

### Logger

```rust
/// Logger
pub struct Logger {
    pub name: String,
    pub level: LogLevel,
    pub targets: Vec<String>,
    pub filters: Vec<LogFilter>,
    pub context: HashMap<String, String>,
}

/// Log levels
pub enum LogLevel {
    Trace,
    Debug,
    Info,
    Warn,
    Error,
    Fatal,
    Off,
}

/// Log entry
pub struct LogEntry {
    pub timestamp: SystemTime,
    pub level: LogLevel,
    pub logger_name: String,
    pub message: String,
    pub context: HashMap<String, String>,
    pub fields: HashMap<String, Value>,
    pub location: Option<Location>,
    pub thread_id: u64,
    pub process_id: u32,
}

/// Log location
pub struct Location {
    pub file: String,
    pub line: u32,
    pub column: u32,
}

/// Log message
pub fn log(&self, level: LogLevel, message: impl Into<String>) -> Result<(), Error>

/// Log with context
pub fn log_with_context(&self, level: LogLevel, message: impl Into<String>, context: HashMap<String, String>) -> Result<(), Error>

/// Log with fields
pub fn log_with_fields(&self, level: LogLevel, message: impl Into<String>, fields: HashMap<String, Value>) -> Result<(), Error>

/// Trace level logging
pub fn trace(&self, message: impl Into<String>) -> Result<(), Error>

/// Debug level logging
pub fn debug(&self, message: impl Into<String>) -> Result<(), Error>

/// Info level logging
pub fn info(&self, message: impl Into<String>) -> Result<(), Error>

/// Warn level logging
pub fn warn(&self, message: impl Into<String>) -> Result<(), Error>

/// Error level logging
pub fn error(&self, message: impl Into<String>) -> Result<(), Error>

/// Fatal level logging
pub fn fatal(&self, message: impl Into<String>) -> Result<(), Error>
```

### Log Sinks

```rust
/// Log sink trait
pub trait LogSink {
    fn write(&mut self, entry: &LogEntry) -> Result<(), Error>;
    fn flush(&mut self) -> Result<(), Error>;
    fn close(&mut self) -> Result<(), Error>;
    fn name(&self) -> &str;
    fn level(&self) -> LogLevel;
}

/// File sink
pub struct FileSink {
    pub name: String,
    pub path: PathBuf,
    pub level: LogLevel,
    pub max_size: u64,
    pub max_files: u32,
    pub compress: bool,
    pub format: LogFormat,
}

/// Syslog sink
pub struct SyslogSink {
    pub name: String,
    pub facility: SyslogFacility,
    pub level: LogLevel,
    pub host: Option<String>,
    pub port: u16,
}

/// Console sink
pub struct ConsoleSink {
    pub name: String,
    pub level: LogLevel,
    pub use_colors: bool,
    pub use_timestamps: bool,
    pub format: LogFormat,
}

/// Create file sink
pub fn file_sink(name: &str, path: PathBuf, level: LogLevel) -> Result<Box<dyn LogSink>, Error>

/// Create syslog sink
pub fn syslog_sink(name: &str, facility: SyslogFacility, level: LogLevel) -> Result<Box<dyn LogSink>, Error>

/// Create console sink
pub fn console_sink(name: &str, level: LogLevel) -> Result<Box<dyn LogSink>, Error>
```

### Log Filters

```rust
/// Log filter
pub struct LogFilter {
    pub name: String,
    pub description: String,
    pub conditions: Vec<FilterCondition>,
    pub actions: Vec<FilterAction>,
    pub enabled: bool,
}

/// Filter conditions
pub enum FilterCondition {
    Level(LogLevel),
    Logger(String),
    Message(String),
    Context(String, String),
    Field(String, Value),
    TimeRange(SystemTime, SystemTime),
}

/// Filter actions
pub enum FilterAction {
    Include,
    Exclude,
    Transform,
    Route(String),
    Drop,
}

/// Create log filter
pub fn create_filter(name: &str, description: &str) -> LogFilter

/// Add condition
pub fn add_condition(&mut self, condition: FilterCondition) -> Result<(), Error>

/// Add action
pub fn add_action(&mut self, action: FilterAction) -> Result<(), Error>

/// Apply filter
pub fn apply(&self, entry: &LogEntry) -> FilterResult
```

### Log Formatting

```rust
/// Log format
pub struct LogFormat {
    pub pattern: String,
    pub fields: Vec<String>,
    pub colors: HashMap<LogLevel, String>,
    pub timestamp_format: String,
}

/// Log value types
pub enum Value {
    String(String),
    Number(i64),
    Float(f64),
    Boolean(bool),
    Null,
    Array(Vec<Value>),
    Object(HashMap<String, Value>),
}

/// Format log entry
pub fn format_entry(&self, entry: &LogEntry) -> String

/// Format timestamp
pub fn format_timestamp(&self, timestamp: SystemTime) -> String

/// Format log level
pub fn format_level(&self, level: LogLevel) -> String
```

## Configuration

### Logging Configuration

```rust
/// Logging configuration
pub struct LoggingConfig {
    pub log_level: LogLevel,
    pub log_dir: PathBuf,
    pub max_log_size: u64,
    pub max_log_files: u32,
    pub compress_logs: bool,
    pub sync_writes: bool,
    pub async_writes: bool,
    pub buffer_size: usize,
    pub flush_interval: u64,
    pub enable_colors: bool,
    pub enable_timestamps: bool,
    pub time_format: String,
    pub default_format: LogFormat,
}

/// Syslog facilities
pub enum SyslogFacility {
    Kernel,
    User,
    Mail,
    Daemon,
    Auth,
    Syslog,
    Lpr,
    News,
    Uucp,
    Cron,
    Authpriv,
    Ftp,
    Ntp,
    Security,
    Console,
    Local0,
    Local1,
    Local2,
    Local3,
    Local4,
    Local5,
    Local6,
    Local7,
}
```

## Usage Examples

### Basic Logging

```rust
use sigmaos_log::LoggingManager;
use sigmaos_log::config::LoggingConfig;
use sigmaos_log::config::LogLevel;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Create logging manager
    let config = LoggingConfig::default();
    let mut lm = LoggingManager::new(config)?;
    lm.initialize()?;
    
    // Create logger
    let logger = lm.create_logger("my_app", LogLevel::Info)?;
    
    // Log messages
    logger.info("Application started")?;
    logger.debug("Debug information")?;
    logger.warn("Warning message")?;
    logger.error("Error occurred")?;
    
    println!("Logging completed");
    
    Ok(())
}
```

### Structured Logging

```rust
use sigmaos_log::LoggingManager;
use sigmaos_log::config::{LogLevel, Value};
use std::collections::HashMap;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut lm = LoggingManager::new(LoggingConfig::default())?;
    lm.initialize()?;
    
    let logger = lm.create_logger("user_service", LogLevel::Info)?;
    
    // Log with context
    let mut context = HashMap::new();
    context.insert("user_id".to_string(), "12345".to_string());
    context.insert("action".to_string(), "login".to_string());
    
    logger.log_with_context(LogLevel::Info, "User logged in", context)?;
    
    // Log with fields
    let mut fields = HashMap::new();
    fields.insert("ip_address".to_string(), Value::String("192.168.1.100".to_string()));
    fields.insert("user_agent".to_string(), Value::String("Mozilla/5.0".to_string()));
    fields.insert("success".to_string(), Value::Boolean(true));
    
    logger.log_with_fields(LogLevel::Info, "Login attempt", fields)?;
    
    Ok(())
}
```

### Log Filters

```rust
use sigmaos_log::{LoggingManager, LogFilter};
use sigmaos_log::config::{FilterCondition, FilterAction, LogLevel};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut lm = LoggingManager::new(LoggingConfig::default())?;
    
    // Create filter
    let mut filter = LogFilter::new("error_filter", "Filter for error messages");
    filter.add_condition(FilterCondition::Level(LogLevel::Error))?;
    filter.add_condition(FilterCondition::Logger("my_app".to_string()))?;
    filter.add_action(FilterAction::Route("error_sink".to_string()))?;
    
    lm.add_filter(filter)?;
    
    // Add sink for errors
    let error_sink = file_sink("error_sink", PathBuf::from("/var/log/errors.log"), LogLevel::Error)?;
    lm.add_sink("error_sink".to_string(), error_sink)?;
    
    lm.initialize()?;
    
    Ok(())
}
```

### Log Rotation

```rust
use sigmaos_log::LoggingManager;
use sigmaos_log::config::{LoggingConfig, FileSink};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Configure log rotation
    let config = LoggingConfig {
        max_log_size: 10 * 1024 * 1024, // 10MB
        max_log_files: 5,
        compress_logs: true,
        ..LoggingConfig::default()
    };
    
    let mut lm = LoggingManager::new(config)?;
    
    // Add file sink with rotation
    let file_sink = FileSink::new()
        .name("app_log")
        .path(PathBuf::from("/var/log/myapp.log"))
        .max_size(10 * 1024 * 1024)
        .max_files(5)
        .compress(true);
    
    lm.add_sink("app_log".to_string(), Box::new(file_sink))?;
    lm.initialize()?;
    
    Ok(())
}
```

### Custom Log Format

```rust
use sigmaos_log::LoggingManager;
use sigmaos_log::config::{LogFormat, LogLevel};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut lm = LoggingManager::new(LoggingConfig::default())?;
    
    // Create custom format
    let format = LogFormat::new()
        .pattern("[{timestamp}] [{level}] [{logger}] {message}")
        .use_colors(true)
        .timestamp_format("%Y-%m-%d %H:%M:%S");
    
    let console_sink = console_sink("console", LogLevel::Debug)?
        .with_format(format);
    
    lm.add_sink("console".to_string(), console_sink)?;
    lm.initialize()?;
    
    Ok(())
}
```

## Best Practices

### Logging Strategy

1. **Appropriate Levels**: Use appropriate log levels
2. **Structured Data**: Use structured logging for better analysis
3. **Performance**: Minimize logging overhead
4. **Security**: Avoid logging sensitive information
5. **Retention**: Implement appropriate log retention policies

### Log Management

1. **Rotation**: Implement log rotation for large logs
2. **Compression**: Compress old log files
3. **Monitoring**: Monitor log file sizes and growth
4. **Backup**: Backup important log files
5. **Cleanup**: Regularly clean up old logs

### Debugging

1. **Trace Logging**: Use trace level for detailed debugging
2. **Context**: Include relevant context in log messages
3. **Correlation**: Use correlation IDs for request tracing
4. **Performance**: Log performance metrics
5. **Errors**: Log errors with stack traces

## Troubleshooting

### Common Issues

1. **Log files too large**: Implement log rotation and compression
2. **Performance impact**: Reduce logging level or use async logging
3. **Missing logs**: Check log level and sink configuration
4. **Disk space issues**: Clean up old logs and implement rotation
5. **Log format issues**: Check log format configuration

### Debugging Tools

- **Log analyzers**: Use tools to analyze log files
- **Log viewers**: Use log viewers for real-time monitoring
- **Performance monitors**: Monitor logging performance
- **Disk usage tools**: Monitor disk space usage
- **Log rotation tools**: Manage log rotation

## See Also

- [Log Destinations](log-destinations.md) - Log output options
- [Log Filtering](log-filtering.md) - Log filtering rules
- [Log Formatting](log-formatting.md) - Log format customization
- [Log Rotation](log-rotation.md) - Log management
- [Performance Monitoring](performance-monitoring.md) - System monitoring

---

*Last updated: $(date)*
*Version: 1.0.0*
