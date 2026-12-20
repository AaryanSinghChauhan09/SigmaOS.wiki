# SigmaOS-make

**Engine:** `compiler_toolchain`  
**Category:** Compilers  
**Language:** rust

Models makefiles, targets, dependencies, rules, variables, pattern rules, and build execution.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-make

## API surface

- enum `TargetType`
- struct `MakeTarget`
- struct `MakeVariable`
- struct `Makefile`
- enum `MakeError`
- struct `MakeManager`
- fn `new()`
- fn `add_makefile()`
- fn `get_makefile()`
- fn `count()`
- fn `add_target()`
- fn `add_variable()`
- fn `clear()`
- fn `parse_makefile()`
