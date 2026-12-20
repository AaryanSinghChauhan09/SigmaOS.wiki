# SigmaOS-system-admin

**Engine:** `sysadmin`  
**Category:** System Services  
**Language:** shell

System administration toolkit (services, disks, logs)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-system-admin

## API surface

- enum `AdminError`
- fn `passwd_path()`
- fn `group_path()`
- fn `shadow_path()`
- struct `PasswdEntry`
- struct `GroupEntry`
- enum `ShadowStatus`
- fn `label()`
- fn `classify_shadow()`
- fn `parse_passwd()`
- fn `parse_group()`
- fn `parse_shadow()`
- struct `Finding`
- enum `Severity`
- fn `is_login_shell()`
- fn `audit()`
- fn `load_live()`
