# SigmaOS-libudev0-shim

**Engine:** `system_library`  
**Category:** System Libraries  
**Language:** rust

libudev.so.0 compatibility shim for SigmaOS with symbol mapping

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-libudev0-shim

## API surface

- enum `ShimError`
- struct `SymbolMap`
- fn `new()`
- fn `resolve()`
- fn `version()`
- struct `Libudev0Shim`
- fn `check_symbol()`
- fn `list_mappings()`
