# SigmaOS-acronis

**Engine:** `security_core`  
**Category:** Security  
**Language:** rust

This crate is currently an empty no_std library scaffold. The only source beyond the crate declaration is a basic arithmetic test; no Acronis backup, recovery, storage, or security functionality is implemented.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-acronis

## API surface

- struct `BackupImage`
- struct `BackupManager`
- enum `BackupError`
- fn `add_image()`
- fn `create_snapshot()`
- fn `get_image()`
- fn `get_snapshot()`
- fn `image_count()`
- fn `new()`
