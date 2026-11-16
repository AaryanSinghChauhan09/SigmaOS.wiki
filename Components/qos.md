# SigmaOS-qos

**Engine:** `common_lib`  
**Category:** Network  
**Language:** rust

Token-bucket policer and strict-priority/DRR schedulers for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-qos

## API surface

- struct `TokenBucket`
- struct `PrioScheduler`
- struct `DrrScheduler`
- enum `Band`
- fn `allow()`
- fn `burst()`
- fn `depth()`
- fn `dequeue()`
- fn `enqueue()`
- fn `is_empty()`
- fn `len()`
- fn `new()`
- fn `rate()`
- fn `refill()`
- fn `tokens()`
- fn `wait_ms()`
