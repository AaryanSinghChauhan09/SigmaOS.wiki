# SigmaOS-aide

**Engine:** `security_tool`  
**Category:** Security  
**Language:** rust

GitHub description is a placeholder; component scope remains unclassified.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-aide

## API surface

- struct `CheckResult`
- struct `IntegrityChecker`
- struct `CheckStatistics`
- struct `CheckerExport`
- struct `MonitoringRule`
- struct `AideConfig`
- struct `DatabaseEntry`
- struct `IntegrityDatabase`
- struct `DatabaseStatistics`
- struct `DatabaseExport`
- struct `FileAttributes`
- struct `FileHash`
- struct `FileEntry`
- struct `Options`
- struct `ReportEntry`
- struct `ReportSummary`
- struct `IntegrityReport`
- struct `Aide`
- enum `CheckStatus`
- enum `RuleType`
- enum `FileType`
- enum `Mode`
- fn `add_email_recipient()`
- fn `add_entry()`
- fn `add_hash_algorithm()`
- fn `add_rule()`
- fn `check()`
- fn `check_files()`
- fn `check_removed_files()`
- fn `clear()`
- fn `disable()`
- fn `disable_email_notifications()`
- fn `disable_real_time_monitoring()`
- fn `disable_verbose_logging()`
- fn `enable()`
- fn `enable_email_notifications()`
- fn `enable_real_time_monitoring()`
- fn `enable_verbose_logging()`
- fn `export_data()`
- fn `generate_report()`
- fn `get_added_entries()`
- fn `get_age_days()`
- fn `get_changed_entries()`
- fn `get_check_result()`
- fn `get_checksum()`
- fn `get_enabled_rules()`
- fn `get_entries()`
