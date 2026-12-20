# SigmaOS-audit-log

**Engine:** `security`  
**Category:** Security  
**Language:** rust

Structured security audit logging with tamper-evident chaining

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-audit-log

## API surface

- enum `EventKind`
- struct `AuditEvent`
- enum `AuditError`
- struct `AuditLog`
- fn `new()`
- fn `append()`
- fn `verify_chain()`
- fn `len()`
- fn `is_empty()`
- fn `events()`
- fn `restore()`
