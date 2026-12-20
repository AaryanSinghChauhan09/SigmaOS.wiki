# SigmaOS-startup-manager

**Engine:** `sysadmin`  
**Category:** System Services  
**Language:** unknown

Startup manager — boot/startup application inventory plus dispatch

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-startup-manager

## API surface

- enum `StartupType`
- fn `parse()`
- fn `as_str()`
- struct `StartupEntry`
- fn `new()`
- fn `set_startup_type()`
- fn `set_delay()`
- fn `set_enabled()`
- fn `should_start()`
- struct `BootManager`
- fn `set_boot_time()`
- fn `get_boot_time()`
- fn `add_entry()`
- fn `get_entry()`
- fn `get_entry_mut()`
- fn `list_entries()`
- fn `list_by_type()`
- fn `list_enabled()`
- fn `list_should_start()`
- fn `enable_entry()`
- fn `disable_entry()`
- fn `remove_entry()`
- fn `simulate_startup()`
- fn `get_statistics()`
- struct `StartupStatistics`
- struct `AutostartEntry`
- fn `load()`
- fn `applies_to()`
- fn `active()`
- enum `SolutoCategory`
- struct `StartupService`
- enum `ServicePriority`
- struct `StartupOptimizationResult`
- trait `StartupOptimizationStrategy`
- struct `StartupAnalysis`
- struct `DependencyBasedOptimizer`
- fn `with_max_parallel()`
- fn `with_delay_threshold()`
- struct `ProfileBasedOptimizer`
- enum `StartupProfile`
