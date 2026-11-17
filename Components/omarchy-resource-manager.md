# SigmaOS-omarchy-resource-manager

**Engine:** `resource_manager`  
**Category:** Utilities  
**Language:** `rust`

Resource Manager for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-resource-manager

## API surface

- struct `CpuQuota`
- struct `IoWeight`
- struct `ResGroup`
- struct `Usage`
- struct `HostBackend`
- struct `FakeBackend`
- struct `OmarchyResourceManager`
- enum `MemLimit`
- enum `ResError`
- trait `ResBackend`
- fn `percent()`
- fn `from_percent()`
- fn `resolve()`
- fn `new()`
- fn `add_group()`
- fn `remove_group()`
- fn `group()`
- fn `groups()`
- fn `provision()`
- fn `apply_limits()`
- fn `assign()`
- fn `unassign()`
- fn `usage()`
- fn `deprovision()`
- fn `over_limit()`
- fn `status_line()`
- fn `save()`
- fn `load()`
- fn `default_path()`
