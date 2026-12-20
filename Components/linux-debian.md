# SigmaOS-linux-debian

**Engine:** `distro_reference`  
**Category:** Linux  
**Language:** rust

Real Debian packaging, control-file and dpkg compatibility core.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-linux-debian

## API surface

- enum `DebPriority`
- enum `DebSection`
- struct `DebControl`
- fn `new()`
- fn `depends_line()`
- fn `to_control_file()`
- fn `to_deb()`
- struct `DpkgQuery`
- fn `status_command()`
- fn `list_command()`
- fn `install_command()`
