# SigmaOS-mkinitcpio-archiso

**Engine:** `init_system`  
**Category:** System Services  
**Language:** rust

SigmaOS mkinitcpio-archiso component (Arch Linux inspired) (upstream: archlinux/mkinitcpio-archiso)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-mkinitcpio-archiso

## API surface

- struct `MkinitcpioConf`
- fn `parse_mkinitcpio_conf()`
- enum `HookError`
- enum `HookKind`
- struct `Hook`
- fn `hook()`
- fn `resolve_order()`
- fn `required_modules()`
- struct `InstallStep`
- struct `InstallPlan`
- struct `InstallContext`
- fn `plan_installs()`
- fn `validate_initramfs()`
