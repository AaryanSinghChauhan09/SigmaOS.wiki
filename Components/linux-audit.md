# SigmaOS-linux-audit

**Engine:** `security`  
**Category:** Security  
**Language:** rust

Linux audit: syscall and event audit records

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-linux-audit

## API surface

- struct `AuditRecord`
- struct `Event`
- struct `LinuxAudit`
- enum `LinuxAuditError`
- fn `add_audit_record()`
- fn `add_event()`
- fn `audit_record_count()`
- fn `event_count()`
- fn `get_audit_record()`
- fn `get_event()`
- fn `new()`
