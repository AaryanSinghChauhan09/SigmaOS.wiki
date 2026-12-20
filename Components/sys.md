# SigmaOS-sys

**Engine:** `unknown`  
**Category:** Unclassified  
**Language:** rust

SigmaOS-sys — shared syscall/ABI abstraction layer.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-sys

## API surface

- enum `AbiError`
- struct `Errno`
- fn `new()`
- struct `InvalidErrno`
- fn `errno()`
- struct `SyscallArgs`
- fn `arg()`
- fn `with_arg()`
- struct `ArgumentIndexError`
- trait `SyscallHandler`
- enum `Capability`
- struct `SyscallEntry`
- enum `TableError`
- struct `SyscallTable`
- fn `register()`
- fn `dispatch()`
- fn `is_empty()`
- fn `len()`
- fn `contains()`
- struct `FnHandler`
