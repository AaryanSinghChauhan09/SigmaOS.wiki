# SigmaOS-capsicum-impl

**Engine:** `security_sandbox`  
**Category:** Security  
**Language:** rust

FreeBSD Capsicum capability-based sandboxing implementation with process isolation and resource restriction

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-capsicum-impl

## API surface

- struct `CapsicumImplItem`
- struct `Event`
- struct `CapsicumImpl`
- enum `CapsicumImplError`
- fn `add_capsicum_impl_item()`
- fn `add_event()`
- fn `capsicum_impl_item_count()`
- fn `event_count()`
- fn `get_capsicum_impl_item()`
- fn `get_event()`
- fn `new()`
