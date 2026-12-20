# SigmaOS-amavisd

**Engine:** `security_tool`  
**Category:** Security  
**Language:** rust

Amavisd-new email scanner model.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-amavisd

## API surface

- struct `Policy`
- struct `Scan`
- enum `AmavisdError`
- struct `Amavisd`
- fn `new()`
- fn `add_policy()`
- fn `policy_count()`
- fn `get_policy()`
- fn `add_scan()`
- fn `get_scan()`
- fn `policy_items()`
- fn `scan_items()`
- fn `save_to()`
- fn `load_from()`
