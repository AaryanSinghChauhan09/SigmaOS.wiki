# SigmaOS-apturl

**Engine:** `sources_manager`  
**Category:** Package Management  
**Language:** shell

apt:// URL handler

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-apturl

## API surface

- enum `AptUrlError`
- enum `InstallAction`
- struct `AptPackageRequest`
- fn `new()`
- fn `with_version()`
- struct `AptUrlRequest`
- fn `parse()`
- fn `to_apt_command()`
- struct `AptUrlBuilder`
- fn `add_package()`
- fn `action()`
- fn `channel()`
- fn `auto_confirm()`
- fn `build()`
