# SigmaOS-omarchy-sa

**Engine:** `security_auditor`  
**Category:** Security  
**Language:** `rust`

Security auditor for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-security-auditor

## API surface

- struct `Finding`
- struct `HostFs`
- struct `SecurityAuditor`
- enum `Severity`
- enum `AuditError`
- trait `AuditFs`
- fn `label()`
- fn `new()`
- fn `run_all()`
- fn `check_world_writable()`
- fn `check_setuid()`
- fn `check_ssh()`
- fn `check_sudoers()`
- fn `check_secret_files()`
- fn `check_sysctl()`
- fn `listening_ports()`
- fn `check_ports()`
- fn `summary()`
- fn `host_auditor()`
