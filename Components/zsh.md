# SigmaOS-zsh

**Engine:** `shell`  
**Category:** Utilities  
**Language:** shell

Zsh shell configuration and plugin integration component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-zsh

## API surface

- struct `ShellPromptTheme`
- struct `ShellAlias`
- struct `ShellFunction`
- struct `EnvironmentVar`
- struct `ZshConfig`
- enum `ZshError`
- fn `add_alias()`
- fn `add_function()`
- fn `alias_count()`
- fn `env_var_count()`
- fn `function_count()`
- fn `generate_config()`
- fn `get_alias()`
- fn `get_env_var()`
- fn `get_function()`
- fn `new()`
- fn `set_autocomplete()`
- fn `set_env_var()`
- fn `set_history()`
- fn `set_theme()`
- fn `sovereign()`
- fn `theme()`
