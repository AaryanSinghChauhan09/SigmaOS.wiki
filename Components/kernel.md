# SigmaOS-kernel

**Engine:** `kernel_core`  
**Category:** System Services  
**Language:** rust

SigmaOS microkernel core (scheduler, VFS, syscall gate, memory)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-kernel

## API surface

- struct `KernelInstance`
- enum `KernelState`
- fn `is_operational()`
- fn `new()`
- fn `tick()`
