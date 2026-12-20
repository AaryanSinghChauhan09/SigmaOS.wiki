# SigmaOS-linux-gentoo

**Engine:** `distro_reference`  
**Category:** Linux  
**Language:** rust

SigmaOS component SigmaOS-linux-gentoo

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-linux-gentoo

## API surface

- struct `State`
- fn `start()`
- fn `stop()`
- enum `UseFlagState`
- struct `PortageConfig`
- fn `to_make_conf()`
- fn `is_use_enabled()`
- struct `EbuildDependency`
- struct `Ebuild`
- fn `atom()`
- fn `resolve_dependencies()`
- struct `EmergeTask`
- fn `new()`
- fn `command()`
- struct `Config`
- struct `Supervisor`
- fn `initialize()`
- fn `is_healthy()`
- fn `portage()`
