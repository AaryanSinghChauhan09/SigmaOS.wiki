# SigmaOS-acronis

**Engine:** `security_core`  
**Category:** Security  
**Language:** rust

This crate is currently an empty no_std library scaffold. The only source beyond the crate declaration is a basic arithmetic test; no Acronis backup, recovery, storage, or security functionality is implemented.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-acronis

## API surface

- struct `BackupImage`
- enum `BackupError`
- struct `BackupManager`
- fn `new()`
- fn `add_image()`
- fn `image_count()`
- fn `get_image()`
- fn `create_snapshot()`
- fn `get_snapshot()`
- fn `scan_dir()`
- fn `save_to()`
- fn `load_from()`
- fn `images()`
- fn `snapshots()`
