# SigmaOS-sigma-adjustments

**Engine:** `sigmaos_component`  
**Category:** System Services  
**Language:** makefile

SigmaOS sigma-adjustments - modular Rust crate for the SigmaOS system

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-sigma-adjustments

## API surface

- struct `SystemAdjuster`
- enum `GovernorMode`
- fn `as_str()`
- fn `generate_sysctl_conf()`
- fn `governor()`
- fn `new()`
- fn `swappiness()`
- fn `vfs_cache_pressure()`
