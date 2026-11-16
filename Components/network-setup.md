# SigmaOS-network-setup

**Engine:** `common_lib`  
**Category:** Network  
**Language:** rust

Network bring-up orchestrator: link detect, addr/gw/mtu steps for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-network-setup

## API surface

- struct `IfaceDesired`
- struct `StepRecord`
- struct `NetworkSetup`
- enum `LinkState`
- enum `StepKind`
- enum `SetupError`
- fn `apply_all()`
- fn `apply_iface()`
- fn `failed()`
- fn `new()`
- fn `records()`
- fn `succeeded()`
