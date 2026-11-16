# SigmaOS-akmod

**Engine:** `kernel_module`  
**Category:** Kernel  
**Language:** rust

No GitHub description is set; component scope remains unclassified.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-akmod

## API surface

- struct `BuildConfig`
- struct `BuildResult`
- struct `ModuleBuilder`
- struct `BuilderStatistics`
- struct `BuildSettings`
- struct `AkmodConfig`
- struct `DependencyNode`
- struct `DependencyGraph`
- struct `DependencyResolver`
- struct `ResolverStatistics`
- struct `KernelVersion`
- struct `KernelInfo`
- struct `KernelConfig`
- struct `ManagerOptions`
- struct `ManagerStatistics`
- struct `AkmodManager`
- struct `ManagerExport`
- struct `ModuleDependency`
- struct `KernelModule`
- struct `BuildFailure`
- enum `BuildStatus`
- enum `ModuleStatus`
- enum `ModuleType`
- enum `DependencyType`
- enum `Mode`
- fn `add_build_failure()`
- fn `add_built_kernel()`
- fn `add_dependency()`
- fn `add_dependency_edge()`
- fn `add_dependent()`
- fn `add_installed_kernel()`
- fn `add_kernel()`
- fn `add_kernel_version()`
- fn `add_log()`
- fn `add_module()`
- fn `add_module_to_build()`
- fn `add_module_to_exclude()`
- fn `add_node()`
- fn `build()`
- fn `build_module()`
- fn `cancel_build()`
- fn `clear()`
- fn `clear_build_failures()`
- fn `delete_build()`
- fn `delete_kernel()`
- fn `delete_module()`
- fn `disable_auto_build()`
- fn `disable_auto_install()`
- fn `disable_debug_info()`
- fn `disable_notifications()`
