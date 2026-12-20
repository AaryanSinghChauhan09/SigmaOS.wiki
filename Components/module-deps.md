# SigmaOS-module-deps

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

Kernel module dependency files — modules.dep/alias parsing, load ordering

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-module-deps

## API surface

- enum `DepFileError`
- struct `DepFile`
- fn `parse()`
- fn `load()`
- fn `dependencies()`
- fn `contains()`
- fn `len()`
- fn `is_empty()`
- fn `modules()`
- fn `resolve()`
- struct `AliasFile`
- fn `lookup()`
- struct `SoftdepFile`
- struct `BuiltinFile`
- struct `ModulesDir`
- fn `resolve_names()`
- fn `resolve_name()`
- fn `find_backend()`
- fn `run_backend()`
- struct `ModulesDep`
- fn `parse_modules_dep()`
- fn `deps_of()`
- fn `has()`
- fn `rdeps_of()`
- fn `load_order()`
- fn `topo_order()`
- fn `cycles()`
- fn `parse_modules_order()`
- fn `parse_modules_builtin()`
- struct `Alias`
- fn `parse_modules_alias()`
