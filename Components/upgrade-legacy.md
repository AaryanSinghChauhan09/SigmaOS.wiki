# SigmaOS-upgrade-legacy

**Engine:** `upgrade`  
**Category:** Package Management  
**Language:** shell

Legacy upgrade path for older releases

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-upgrade-legacy

## API surface

- enum `ComponentError`
- struct `Service`
- fn `new()`
- fn `start()`
- fn `stop()`
- fn `is_running()`
- enum `MigrationStep`
- fn `describe()`
- struct `MigrationPlan`
- fn `len()`
- fn `is_empty()`
- fn `apply()`
- fn `validate()`
- fn `plan()`
- struct `Version`
- fn `parse()`
- enum `Channel`
- fn `channel_for()`
- fn `is_upgradeable()`
- struct `Config`
- fn `from_file()`
- fn `to_file()`
- fn `process()`
