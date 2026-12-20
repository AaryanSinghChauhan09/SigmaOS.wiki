# SigmaOS-security-audit

**Engine:** `security_core`  
**Category:** Security  
**Language:** unknown

Security audit component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-security-audit

## API surface

- enum `Severity`
- fn `as_str()`
- enum `VulnerabilityType`
- struct `Vulnerability`
- fn `new()`
- fn `with_description()`
- fn `with_url()`
- struct `SecurityAudit`
- fn `add_vulnerability()`
- fn `remove_vulnerability()`
- fn `get_vulnerability()`
- fn `list_by_package()`
- fn `list_by_severity()`
- fn `list_critical()`
- fn `stats()`
- fn `state_path()`
- fn `save_to()`
- fn `load_from()`
- fn `to_json()`
- fn `from_json()`
- enum `SecuritySeverity`
- struct `SecurityIssue`
- fn `resolve()`
- fn `reopen()`
- struct `SecurityReport`
- fn `with_issue()`
- fn `with_timestamp()`
- fn `critical_issue_count()`
- fn `high_issue_count()`
- fn `total_unresolved()`
- struct `SigmaSecurityAudit`
- fn `add_report()`
- fn `get_report()`
- fn `get_report_mut()`
- fn `list_reports()`
- fn `remove_report()`
- fn `report_count()`
- fn `total_critical_issues()`
- fn `total_high_issues()`
- fn `init_sigmasecurityaudit()`
