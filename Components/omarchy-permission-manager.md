# SigmaOS-omarchy-permission-manager

**Engine:** `permission_manager`  
**Category:** Utilities  
**Language:** `rust`

Permission Manager for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-permission-manager

## API surface

- struct `Mode`
- struct `PermRule`
- struct `HostFs`
- struct `MemFs`
- struct `AuditFinding`
- struct `OmarchyPermManager`
- enum `PermError`
- trait `PermFs`
- fn `parse()`
- fn `octal()`
- fn `rwx()`
- fn `is_world_writable()`
- fn `is_setuid()`
- fn `is_setgid()`
- fn `is_sticky()`
- fn `risk()`
- fn `new()`
- fn `add()`
- fn `add_rule()`
- fn `remove_rule()`
- fn `rules()`
- fn `audit()`
- fn `remediate()`
- fn `check_path()`
- fn `status_line()`
- fn `save()`
- fn `load()`
- fn `default_path()`
