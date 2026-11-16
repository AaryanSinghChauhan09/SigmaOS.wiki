# SigmaOS-rcu

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

RCU: read-copy-update grace period and callbacks

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-rcu

## API surface

- struct `RcuCallback`
- struct `Event`
- struct `Rcu`
- enum `RcuError`
- fn `add_event()`
- fn `add_rcu_callback()`
- fn `event_count()`
- fn `get_event()`
- fn `get_rcu_callback()`
- fn `new()`
- fn `rcu_callback_count()`
