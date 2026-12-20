# SigmaOS-reflector

**Engine:** `mirror_tool`  
**Category:** Package Management  
**Language:** rust

Mirror reflector service for SigmaOS with latency-based mirror ranking

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-reflector

## API surface

- enum `ReflectorError`
- struct `Mirror`
- struct `ReflectorConfig`
- struct `ReflectorManager`
- fn `new()`
- fn `save()`
- fn `add_mirror()`
- fn `remove_mirror()`
- fn `get_mirror()`
- fn `list_mirrors()`
- fn `set_config()`
- fn `top_mirrors()`
- fn `mark_updated()`
