# SigmaOS-module-blacklist

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

module blacklist component

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-module-blacklist

## API surface

- enum `BlacklistError`
- struct `ModuleRule`
- fn `validate_module()`
- struct `ModuleBlacklist`
- fn `new()`
- fn `available_modules()`
- fn `rules()`
- fn `blacklisted()`
- fn `blacklist()`
- fn `unblacklist()`
- fn `is_blacklisted()`
- fn `is_loaded()`
