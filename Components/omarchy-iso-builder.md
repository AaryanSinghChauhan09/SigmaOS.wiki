# SigmaOS-omarchy-iso-builder

**Engine:** `iso_builder`  
**Category:** Utilities  
**Language:** `rust`

ISO Builder for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-iso-builder

## API surface

- struct `BootEntrySpec`
- struct `IsoPackage`
- struct `IsoProfile`
- struct `BuildPlan`
- struct `OmarchyIsoBuilder`
- enum `FsKind`
- enum `Compression`
- enum `IsoError`
- fn `label()`
- fn `new()`
- fn `profile()`
- fn `profiles()`
- fn `count()`
- fn `add_profile()`
- fn `plan()`
- fn `render_entries_conf()`
- fn `render_package_list()`
- fn `save_to()`
- fn `load_from()`
- fn `state_path()`
- fn `status_line()`
