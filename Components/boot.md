# SigmaOS-boot

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** rust

Boot protocol, image, and verified-boot primitives for SigmaOS.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-boot

## API surface

- struct `BootTracker`
- enum `BootPhase`
- enum `BootState`
- enum `BootError`
- fn `advance()`
- fn `fail()`
- fn `name()`
- fn `new()`
- fn `start()`
- fn `state()`
- fn `success()`
- fn `total_duration_ms()`
