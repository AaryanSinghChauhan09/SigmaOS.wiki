# SigmaOS-network

**Engine:** `net_core`  
**Category:** Network  
**Language:** rust

Networking stack: TCP/IP, TLS, mDNS discovery

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-network

## API surface

- enum `LinkState`
- enum `AddressMode`
- struct `Interface`
- fn `new()`
- fn `validate_cidr()`
- fn `validate_interface_name()`
- struct `NetworkManager`
- fn `add_interface()`
- fn `get()`
- fn `get_mut()`
- fn `up()`
- fn `down()`
- fn `set_static()`
- fn `set_dhcp()`
- fn `connect_wifi()`
- fn `disconnect()`
- fn `list()`
- fn `online()`
