# SigmaOS-boot_config

**Engine:** `kernel_core`  
**Category:** System Services  
**Language:** rust

A Rust model for boot-menu settings, kernel parameters, and boot entries. It formats command-line parameters and generates GRUB-style configuration text in memory.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-boot_config

## API surface

- struct `BootMenuConfig`
- struct `KernelParameter`
- struct `BootEntry`
- struct `BootConfigManager`
- enum `ParameterCategory`
- fn `add_boot_entry()`
- fn `add_kernel_parameter()`
- fn `generate_grub_config()`
- fn `get_boot_entries()`
- fn `get_default_entry()`
- fn `get_kernel_cmdline()`
- fn `get_kernel_parameters()`
- fn `get_menu_config()`
- fn `get_parameters_by_category()`
- fn `get_recommended_parameters()`
- fn `new()`
- fn `remove_kernel_parameter()`
- fn `set_default_entry()`
- fn `set_menu_config()`
- fn `to_cmdline()`
- fn `validate()`
- fn `with_category()`
- fn `with_default()`
- fn `with_default_entry()`
- fn `with_hidden_timeout()`
- fn `with_initrd()`
- fn `with_options()`
- fn `with_quiet_boot()`
- fn `with_temporary()`
- fn `with_timeout()`
