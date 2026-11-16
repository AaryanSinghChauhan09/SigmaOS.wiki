# SigmaOS-io-uring

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

io_uring: async I/O submission/completion rings

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-io-uring

## API surface

- struct `IoUringRequest`
- struct `Event`
- struct `IoUring`
- enum `IoUringError`
- fn `add_event()`
- fn `add_io_uring_request()`
- fn `event_count()`
- fn `get_event()`
- fn `get_io_uring_request()`
- fn `io_uring_request_count()`
- fn `new()`
