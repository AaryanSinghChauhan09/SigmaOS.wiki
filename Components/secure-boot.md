# SigmaOS-secure-boot

**Engine:** `boot`  
**Category:** Boot  
**Language:** rust

Secure Boot integration: UEFI shim, signed kernel, lockdown, TPM2

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-secure-boot

## API surface

- struct `Plan`
- struct `Component`
- enum `PlanError`
- fn `add_step()`
- fn `is_empty()`
- fn `len()`
- fn `name()`
- fn `new()`
- fn `run()`
- fn `validate()`
