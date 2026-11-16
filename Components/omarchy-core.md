# SigmaOS-omarchy-core

**Engine:** `core_lib`  
**Category:** System Services  
**Language:** rust

Core components for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-core

## API surface

- struct `Service`
- struct `Message`
- struct `RpcRequest`
- struct `CoreRuntime`
- enum `ServiceState`
- enum `RpcResponse`
- enum `CoreError`
- fn `as_str()`
- fn `health()`
- fn `messages()`
- fn `new()`
- fn `next_rpc_id()`
- fn `publish()`
- fn `register()`
- fn `rpc_request()`
- fn `rpc_route()`
- fn `service()`
- fn `service_count()`
- fn `subscribe()`
- fn `transition()`
