# SigmaOS-secure-boot

**Engine:** `boot`  
**Category:** Boot  
**Language:** rust

Secure Boot integration: UEFI shim, signed kernel, lockdown, TPM2

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-secure-boot

## API surface

- struct `SecureBootState`
- fn `read_state()`
- fn `status_lines()`
- fn `get_var()`
- enum `PlanError`
- struct `Plan`
- fn `new()`
- fn `add_step()`
- fn `len()`
- fn `is_empty()`
- fn `validate()`
- fn `run()`
- struct `Component`
- fn `name()`
