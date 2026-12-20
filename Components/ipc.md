# SigmaOS-ipc

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** rust

SigmaOS inter-process communication primitives

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-ipc

## API surface

- enum `IpcError`
- struct `Sender`
- struct `Receiver`
- fn `channel()`
- fn `send()`
- fn `close()`
- fn `recv()`
- fn `recv_timeout()`
- fn `try_recv()`
- struct `NamespaceId`
- fn `raw()`
- fn `next_namespace_id()`
- enum `KernelNamespaceType`
- enum `NamespaceError`
- trait `KernelNamespace`
- enum `HelenIpcError`
- struct `HelenMessage`
- fn `new()`
- fn `with_args()`
- struct `Answerbox`
- fn `can_send_async()`
- fn `increment_async()`
- fn `decrement_async()`
- struct `Phone`
- fn `connect()`
- fn `disconnect()`
- fn `is_connected()`
- struct `IrqRegistration`
- fn `set_top_half_handler()`
- fn `increment_counter()`
- fn `get_counter()`
- trait `TopHalfHandler`
- struct `SimpleTopHalfHandler`
- struct `HelenIpcManager`
- fn `create_answerbox()`
- fn `create_phone()`
- fn `connect_phone_to_answerbox()`
- fn `send_async()`
- fn `forward_message()`
- fn `dispatch_message()`
