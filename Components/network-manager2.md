# SigmaOS-network-manager2

**Engine:** `Rust`  
**Category:** System  
**Language:** 

Network Manager network manager compatibility layer for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-network-manager2

## API surface

- enum `InterfaceState`
- enum `ConnectionType`
- struct `NetworkInterface`
- fn `new()`
- fn `with_ip()`
- fn `with_gateway()`
- fn `with_mac()`
- fn `up()`
- fn `down()`
- struct `NetworkConnection`
- fn `with_auto_connect()`
- fn `activate()`
- fn `deactivate()`
- struct `SigmaNetwork`
- fn `add_interface()`
- fn `get_interface()`
- fn `get_interface_mut()`
- fn `list_interfaces()`
- fn `remove_interface()`
- fn `add_connection()`
- fn `get_connection()`
- fn `get_connection_mut()`
- fn `list_connections()`
- fn `remove_connection()`
- fn `add_dns_server()`
- fn `get_dns_servers()`
- fn `interface_count()`
- fn `connection_count()`
- fn `init_sigmanetwork()`
- fn `get_sigmanetwork()`
- enum `ConnectionState`
- enum `IPMethod`
- enum `WiFiSecurity`
- struct `IPAddress`
- struct `DNSServer`
- struct `Connection`
- struct `NetworkDevice`
- struct `NetworkManager`
- fn `activate_connection()`
- fn `deactivate_connection()`
