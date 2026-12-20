# SigmaOS-toolchain

**Engine:** `compiler_toolchain`  
**Category:** Compilers  
**Language:** rust

Defines the build targets SigmaOS produces and the flags/linker settings each requires: - `x86_64-unknown-none` — bare-metal kernel (no libc, no OS) - `x86_64-unknown-linux-gnu` — hosted userland tools - `aarch64-unknown-none` — ARM64 bare-metal kernel

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-toolchain

## API surface

- enum `ToolchainError`
- enum `Arch`
- enum `Env`
- struct `Target`
- fn `triple()`
- fn `is_bare_metal()`
- struct `FlagProfile`
- fn `flag_profile()`
- fn `target_spec_json()`
- struct `SysrootLayout`
- fn `sysroot_layout()`
- struct `ToolchainConfig`
- fn `default_target_triple()`
