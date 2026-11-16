# SigmaOS-apparmor

**Engine:** `security`  
**Category:** Security  
**Language:** rust

No GitHub description is set; component scope remains unclassified.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-apparmor

## API surface

- struct `Attachment`
- struct `AuditEvent`
- struct `ManagerStatistics`
- struct `ApparmorManager`
- struct `ManagerExport`
- struct `Options`
- struct `Profile`
- struct `Rule`
- struct `Model`
- enum `AttachmentState`
- enum `AuditKind`
- enum `AuditResult`
- enum `Mode`
- enum `ProfileKind`
- enum `ProfileMode`
- enum `ProfileState`
- enum `RuleKind`
- enum `RuleAction`
- fn `add_audit_event()`
- fn `add_profile()`
- fn `add_rule()`
- fn `attach()`
- fn `attach_profile()`
- fn `clear_audit_events()`
- fn `deny()`
- fn `detach()`
- fn `detach_profile()`
- fn `export_data()`
- fn `file()`
- fn `get_active_attachments()`
- fn `get_age_seconds()`
- fn `get_attachment()`
- fn `get_attachment_mut()`
- fn `get_audit_events_by_kind()`
- fn `get_denied_events()`
- fn `get_enforcing_profiles()`
- fn `get_profile()`
- fn `get_profile_mut()`
- fn `get_profiles_by_kind()`
- fn `get_statistics()`
- fn `get_uptime()`
- fn `import_data()`
- fn `initialize()`
