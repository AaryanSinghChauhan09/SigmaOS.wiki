# SigmaOS-system-call

**Engine:** `system_core`  
**Category:** System Services  
**Language:** unknown

System call component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-system-call

## API surface

- enum `SyscallClass`
- fn `syscall_name()`
- fn `syscall_number()`
- fn `classify()`
- struct `SyscallEvent`
- fn `parse_proc_syscall()`
- fn `current_syscall()`
- struct `StraceRow`
- fn `parse_strace_c()`
- fn `strace_summary()`
- fn `class_totals()`
