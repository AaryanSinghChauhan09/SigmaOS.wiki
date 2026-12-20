# SigmaOS-network-manager

**Engine:** `net_core`  
**Category:** Network  
**Language:** unknown

Network manager component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-network-manager

## API surface

- enum `LinkState`
- struct `NetInterface`
- struct `Route`
- enum `NetError`
- struct `NetworkManager`
- fn `new()`
- fn `add_interface()`
- fn `set_link_state()`
- fn `add_route()`
- fn `remove_route()`
- fn `interface_count()`
- fn `route_count()`
- fn `get_interface()`
- fn `interfaces()`
- fn `routes()`
