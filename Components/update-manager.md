# SigmaOS-update-manager

**Engine:** `update_checker`  
**Category:** Package Management  
**Language:** unknown

Update manager component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-update-manager

## API surface

- enum `UpdateLevel`
- fn `parse()`
- fn `as_str()`
- enum `UpdateCategory`
- struct `UpdatePackage`
- fn `new()`
- fn `set_size()`
- fn `set_description()`
- fn `set_source()`
- fn `mark_security()`
- struct `UpdateConfig`
- struct `UpdateManager`
- fn `with_config()`
- fn `set_config()`
- fn `get_config()`
- fn `add_blacklist()`
- fn `remove_blacklist()`
- fn `check_updates()`
- fn `get_updates()`
- fn `get_updates_by_level()`
- fn `get_security_updates()`
- fn `get_kernel_updates()`
- fn `install_update()`
- fn `install_safety_updates()`
- fn `install_security_updates()`
- fn `install_all_updates()`
- fn `get_statistics()`
- struct `UpdateStatistics`
- enum `UpdateType`
- enum `UpdateState`
- struct `Update`
- fn `set_state()`
- fn `set_critical()`
- fn `is_installed()`
- fn `is_update_critical()`
- struct `UpdateSchedule`
- fn `enable()`
- fn `disable()`
- fn `set_auto_install()`
- fn `is_enabled()`
