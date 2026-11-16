# SigmaOS-package-db

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** rust

Package database: installed package tracking

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-package-db

## API surface

- struct `PackageRecord`
- struct `Event`
- struct `PackageDb`
- enum `PackageDbError`
- fn `add_event()`
- fn `add_package_record()`
- fn `event_count()`
- fn `get_event()`
- fn `get_package_record()`
- fn `new()`
- fn `package_record_count()`
