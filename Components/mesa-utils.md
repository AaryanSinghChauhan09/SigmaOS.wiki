# SigmaOS-mesa-utils

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS SigmaOS-mesa-utils component

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-mesa-utils

## API surface

- struct `GlVersion`
- enum `GlProfile`
- fn `new()`
- fn `as_string()`
- fn `supports()`
- struct `GlInfo`
- fn `has_extension()`
- fn `extension_count()`
- fn `gl_version_at_least()`
- struct `GlMemory`
- fn `usage_percent()`
- struct `VulkanInfo`
- struct `GpuQuery`
- struct `GpuDevice`
- fn `type_str()`
- fn `glxinfo_report()`
- struct `IcdInfo`
- fn `discover_icds()`
- fn `gl_info_from_glxinfo()`
- fn `glxinfo_info()`
- fn `vulkan_info_from_summary()`
- fn `vulkaninfo_info()`
- fn `collect()`
- fn `discover_gpus()`
- enum `MesaError`
