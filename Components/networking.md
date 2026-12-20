# SigmaOS-networking

**Engine:** `net_core`  
**Category:** Network  
**Language:** rust

SigmaOS networking stack and protocol implementations

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-networking

## API surface

- enum `ConnState`
- enum `ConnError`
- struct `Connection`
- fn `new()`
- fn `state()`
- fn `endpoint()`
- fn `is_connected()`
- fn `bytes_sent()`
- fn `bytes_recv()`
- fn `connect()`
- fn `disconnect()`
- fn `send()`
- fn `recv()`
- fn `record_send()`
- fn `record_recv()`
- struct `Endpoint`
- fn `loopback()`
- fn `any()`
- enum `DnsError`
- trait `Resolver`
- struct `StaticResolver`
- fn `add()`
- struct `Config`
- trait `Component`
- enum `ComponentStatus`
- struct `Networking`
- fn `from_config_file()`
