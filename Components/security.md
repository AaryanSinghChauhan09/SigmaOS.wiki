# SigmaOS-security

**Engine:** `security_core`  
**Category:** Security  
**Language:** rust

Privilege separation, LSM hooks, secure defaults

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-security

## API surface

- enum `PrivilegeLevel`
- struct `PrivilegeRequest`
- struct `SigmaPrivilegeManager`
- fn `new()`
- fn `check_privilege()`
- fn `request_privilege()`
- fn `get_requests()`
- enum `SecurityError`
- enum `Severity`
- fn `from_score()`
- struct `Vulnerability`
- fn `with_fix()`
- fn `is_fixed()`
- struct `SecurityAuditor`
- fn `register()`
- fn `audit_package()`
- fn `unpatched_at_severity()`
- fn `count()`
- fn `count_by_severity()`
- enum `Action`
- enum `Rule`
- struct `SubjectPolicy`
- fn `allow()`
- fn `deny()`
- fn `check()`
- struct `PolicyEngine`
- fn `register_policy()`
- fn `enforce()`
- fn `subject_count()`
- enum `Capability`
- struct `ProcessPrivileges`
- fn `with_cap()`
- fn `set_no_new_privs()`
- fn `has_cap()`
- fn `is_no_new_privs()`
- fn `is_root()`
