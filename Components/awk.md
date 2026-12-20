# SigmaOS-awk

**Engine:** `system_tool`  
**Category:** System Utilities  
**Language:** rust

AWK interpreter: pattern-action rules, BEGIN/END, fields, arrays, regex match, C-style and for-in loops, print/printf with redirects.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-awk

## API surface

- struct `Program`
- struct `Rule`
- enum `Expr`
- enum `BinOp`
- enum `UnOp`
- enum `Stmt`
- enum `AwkError`
- enum `Value`
- struct `Vm`
- fn `new()`
- fn `set_var()`
- fn `run()`
- fn `sprintf()`
- fn `run_program()`
