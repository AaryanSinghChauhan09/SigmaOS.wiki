# SigmaOS-omarchy-load-balancer

**Engine:** `load_balancer`  
**Category:** Utilities  
**Language:** `rust`

Load Balancer for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-load-balancer

## API surface

- struct `Backend`
- struct `HostBackend`
- struct `FakeBackend`
- struct `OmarchyLoadBalancer`
- struct `PoolStats`
- enum `Health`
- enum `Policy`
- enum `LbError`
- trait `LbBackend`
- fn `as_str()`
- fn `parse()`
- fn `new()`
- fn `eligible()`
- fn `set_probe()`
- fn `add_backend()`
- fn `remove_backend()`
- fn `backend()`
- fn `backends()`
- fn `drain()`
- fn `probe_all()`
- fn `next()`
- fn `conn_open()`
- fn `conn_close()`
- fn `report_result()`
- fn `reset_circuit()`
- fn `stats()`
- fn `set_policy()`
- fn `status_line()`
- fn `save()`
- fn `load()`
- fn `default_path()`
