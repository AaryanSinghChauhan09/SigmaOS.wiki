# SigmaOS-dracut

**Engine:** `boot`  
**Category:** Boot  
**Language:** rust

dracut-style initramfs assembly from module directories plus backend dispatch

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-dracut

## API surface

- fn `find_backend()`
- fn `run_backend()`
- enum `ModuleError`
- struct `Module`
- struct `DracutBuilder`
- fn `new()`
- fn `add_module()`
- fn `staging()`
- fn `install()`
- fn `pack()`
- fn `cleanup()`
