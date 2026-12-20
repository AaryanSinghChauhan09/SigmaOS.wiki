# SigmaOS-recovery-boot

**Engine:** `boot`  
**Category:** Boot  
**Language:** rust

recovery boot component

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-recovery-boot

## API surface

- struct `Boot`
- fn `parse_list_boots()`
- struct `JournalError`
- enum `FailureCategory`
- fn `severity()`
- fn `label()`
- fn `classify()`
- fn `extract_errors()`
- struct `BootHealth`
- fn `unhealthy()`
- fn `recovery_plan()`
- fn `analyze_previous()`
