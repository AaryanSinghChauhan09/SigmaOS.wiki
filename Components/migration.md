# SigmaOS-migration

**Engine:** `meta_concept`  
**Category:** Documentation  
**Language:** unknown

System migration: import from other distros, data transfer, dual-boot setup

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-migration

## API surface

- struct `State`
- fn `start()`
- fn `stop()`
- enum `MigrationStatus`
- struct `Migration`
- struct `SigmaMigrationManager`
- fn `new()`
- fn `add_migration()`
- fn `get_migrations()`
- fn `get_migration()`
- fn `apply_migration()`
- fn `rollback_migration()`
- fn `get_pending_migrations()`
- enum `ComponentError`
- struct `Component`
- fn `init()`
- fn `is_ready()`
- fn `run()`
- fn `reset()`
