# SigmaOS-kconfig

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

Kconfig language and .config file model (kernel-style)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-kconfig

## API surface

- enum `Expr`
- enum `Tri`
- fn `is_set()`
- fn `eval()`
- fn `parse_expr()`
- enum `SymType`
- fn `parse()`
- struct `Symbol`
- struct `Choice`
- struct `Menu`
- struct `Comment`
- struct `Kconfig`
- fn `visible_symbols()`
- fn `active_choices()`
- fn `parse_kconfig()`
- enum `ConfigValue`
- fn `parse_config()`
- fn `config_to_tri()`
- fn `render_config()`
- fn `find_backend()`
- fn `run_backend()`
