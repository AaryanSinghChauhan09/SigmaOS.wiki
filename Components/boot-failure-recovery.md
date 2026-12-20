# SigmaOS-boot-failure-recovery

**Engine:** `boot`  
**Category:** Boot  
**Language:** rust

boot failure recovery component

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-boot-failure-recovery

## API surface

- fn `journalctl_bin()`
- fn `systemctl_bin()`
- struct `BootError`
- struct `FailedUnit`
- enum `ErrorClass`
- fn `classify()`
- fn `parse_journal_errors()`
- fn `parse_failed_units()`
- struct `BootReport`
- fn `is_healthy()`
- fn `class_counts()`
- fn `suggestions()`
- fn `collect()`
