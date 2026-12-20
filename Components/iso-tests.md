# SigmaOS-iso-tests

**Engine:** `testing`  
**Category:** Testing  
**Language:** unknown

ISO smoke tests: boot, install, desktop, app, and recovery test automation

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-iso-tests

## API surface

- struct `State`
- fn `start()`
- fn `stop()`
- enum `IsoTestError`
- struct `IsoTestResult`
- fn `ok()`
- fn `with_error()`
- struct `IsoTester`
- fn `new()`
- fn `with_min_size()`
- fn `validate_size()`
- fn `check_boot_signature()`
- fn `compute_checksum()`
- fn `test_iso()`
