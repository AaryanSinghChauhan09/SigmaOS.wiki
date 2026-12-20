# SigmaOS-boot

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** rust

Boot protocol, image, and verified-boot primitives for SigmaOS.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-boot

## API surface

- enum `BootPhase`
- fn `name()`
- fn `from_name()`
- enum `BootState`
- enum `BootError`
- struct `BootTracker`
- fn `new()`
- fn `start()`
- fn `advance()`
- fn `fail()`
- fn `success()`
- fn `state()`
- fn `total_duration_ms()`
- fn `phases()`
