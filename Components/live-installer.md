# SigmaOS-live-installer

**Engine:** `installer`  
**Category:** Utilities  
**Language:** unknown

Live installer component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-live-installer

## API surface

- enum `FsType`
- fn `label()`
- struct `Partition`
- enum `InstallStep`
- enum `StepState`
- struct `Step`
- enum `InstallError`
- struct `SigmaOSInstaller`
- struct `Disk`
- fn `new()`
- fn `select_disk()`
- fn `partition_plan()`
- fn `advance()`
- fn `run_full()`
- fn `set_user()`
- fn `add_package()`
- fn `progress()`
- fn `status_line()`
- fn `step()`
- fn `current_step()`
- enum `FirmwareMode`
- fn `parse()`
- struct `PreseedConfig`
- fn `into_installer()`
