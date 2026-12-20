# SigmaOS-fallback-boot

**Engine:** `boot`  
**Category:** Boot  
**Language:** rust

fallback boot component

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-fallback-boot

## API surface

- struct `BootCount`
- fn `parse()`
- fn `render()`
- fn `eligible()`
- fn `record_attempt()`
- fn `mark_success()`
- struct `BootEntry`
- fn `parse_bls()`
- fn `parse_grub_entry()`
- fn `select_boot()`
- fn `record_failure()`
- fn `record_success()`
- fn `load_bls_dir()`
- fn `rewrite_count()`
