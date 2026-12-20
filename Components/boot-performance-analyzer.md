# SigmaOS-boot-performance-analyzer

**Engine:** `boot`  
**Category:** Boot  
**Language:** rust

boot performance analyzer

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-boot-performance-analyzer

## API surface

- struct `BlameEntry`
- struct `BootSummary`
- struct `ChainEntry`
- enum `AnalyzeError`
- fn `available()`
- fn `parse_duration_token()`
- fn `blame()`
- fn `parse_blame()`
- fn `summary()`
- fn `parse_summary()`
- fn `critical_chain()`
- fn `parse_critical_chain()`
- struct `ServiceBootTime`
- enum `ServiceStatus`
- struct `BootAnalysis`
- struct `BootAnalyzer`
- fn `new()`
- fn `init()`
- fn `record_service_start()`
- fn `record_service_end()`
- fn `set_boot_time()`
- fn `get_boot_time()`
- fn `analyze()`
- fn `get_critical_path()`
- fn `get_service_time()`
- fn `set_enabled()`
- fn `init_boot_analyzer()`
- fn `get_boot_analyzer()`
- fn `analyze_boot_time()`
- fn `analyze_blame()`
- fn `analyze_critical_chain()`
