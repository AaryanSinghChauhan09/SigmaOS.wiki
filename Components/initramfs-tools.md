# SigmaOS-initramfs-tools

**Engine:** `boot`  
**Category:** Boot  
**Language:** rust

mkinitramfs-style initramfs builder — conf.d parsing, hooks, image naming

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-initramfs-tools

## API surface

- enum `MkError`
- struct `BuildReport`
- struct `MkInitramfs`
- fn `build()`
- fn `parse_initramfs_conf()`
- fn `parse_modules_file()`
- fn `find_backend()`
- fn `run_backend()`
- struct `InitramfsConfig`
- fn `get()`
- fn `modules_mode()`
- fn `compress_prog()`
- fn `root()`
- fn `resume()`
- fn `boot_dir()`
- fn `keymap()`
- fn `load_config()`
- struct `Hook`
- enum `HookOrigin`
- fn `scan_hooks()`
- fn `default_kernel_version()`
- fn `initrd_path()`
- struct `InitramfsPlan`
- fn `plan()`
- fn `update_argv()`
- enum `UpdateAction`
- fn `parse_update_args()`
