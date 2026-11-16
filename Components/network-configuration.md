# SigmaOS-network-configuration

**Engine:** `common_lib`  
**Category:** Network  
**Language:** rust

Interface IP config model: CIDR, gateways, render/parse for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-network-configuration

## API surface

- struct `IfAddr`
- struct `IfaceConfig`
- struct `NetConfig`
- enum `AddrMethod`
- enum `IpAddr`
- enum `NetConfigError`
- fn `add()`
- fn `broadcast()`
- fn `host_count()`
- fn `is_v4()`
- fn `is_v6()`
- fn `max_prefix()`
- fn `network()`
- fn `new()`
- fn `parse()`
- fn `parse_cidr()`
- fn `render()`
- fn `static_addr()`
- fn `validate()`
