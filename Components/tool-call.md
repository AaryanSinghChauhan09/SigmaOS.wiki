# SigmaOS-tool-call

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** unknown

Pluggable tool registry — Tool trait, dispatch, builtins (echo/env/time/uuid), call accounting

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-tool-call

## API surface

- trait `Tool`
- enum `ToolError`
- struct `ToolRegistry`
- fn `new()`
- fn `with_builtins()`
- fn `register()`
- fn `contains()`
- fn `names()`
- fn `list()`
- fn `call()`
- fn `call_count()`
- fn `error_count()`
