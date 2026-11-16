# SigmaOS-arch

**Engine:** `plugin_registry`  
**Category:** Utilities  
**Language:** rust

Architecture and hardware abstraction code for SigmaOS. The crate exposes arch and re-exports its Arch interface. The current module tree contains shared HAL and portability code, x86_64 support, and target-gated AArch64 and RISC-V modules.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-arch

## API surface

- struct `Tool`
- struct `Component`
- enum `ToolError`
- fn `name()`
- fn `new()`
- fn `run()`
