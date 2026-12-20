# SigmaOS-arch-update

**Engine:** `update_manager`  
**Category:** Utilities  
**Language:** rust

Update notifier and management: check for and install system updates with desktop notifications

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-arch-update

## API surface

- struct `PackageUpdate`
- struct `ParseError`
- struct `CommandOutput`
- struct `SystemCommandRunner`
- struct `PacmanUpdateManager`
- enum `UpdateError`
- trait `CommandRunner`
- fn `apply_upgrade()`
- fn `check_updates()`
- fn `new()`
- fn `parse_upgrade_list()`
- fn `with_runner()`
