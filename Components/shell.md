# SigmaOS-shell

**Engine:** `shell_config`  
**Category:** Developer Tools  
**Language:** unknown

Shell component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-shell

## API surface

- enum `ShellType`
- enum `ModuleType`
- struct `ShellModule`
- fn `new()`
- fn `enable()`
- fn `disable()`
- fn `set_priority()`
- fn `is_enabled()`
- struct `ShellConfig`
- fn `add_module()`
- fn `set_active()`
- fn `is_config_active()`
- struct `SigmaQuickshell`
- fn `start()`
- fn `stop()`
- fn `is_running()`
- fn `remove_module()`
- fn `get_module()`
- fn `list_modules()`
- fn `list_modules_by_type()`
- fn `list_enabled_modules()`
- fn `enable_module()`
- fn `disable_module()`
- fn `add_config()`
- fn `remove_config()`
- fn `get_config()`
- fn `list_configs()`
- fn `list_configs_by_shell()`
- fn `activate_config()`
- fn `generate_config()`
- fn `reload_config()`
- fn `module_count()`
- fn `config_count()`
- fn `init_sigmaquickshell()`
- fn `get_sigmaquickshell()`
- fn `add_shell_module()`
- fn `generate_shell_config()`
- enum `ShellError`
- enum `ShellComponent`
- struct `AppEntry`
