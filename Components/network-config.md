# SigmaOS-network-config

**Engine:** `net_core`  
**Category:** Network  
**Language:** unknown

Network config component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-network-config

## API surface

- enum `NetworkConfigError`
- enum `InterfaceType`
- enum `InterfaceStatus`
- enum `IpConfigMethod`
- struct `NetworkInterface`
- fn `new()`
- fn `set_mac_address()`
- fn `set_ip_address()`
- fn `set_subnet_mask()`
- fn `set_gateway()`
- fn `add_dns_server()`
- fn `remove_dns_server()`
- fn `set_ip_config_method()`
- fn `set_status()`
- fn `set_default()`
- fn `is_up()`
- fn `is_default_interface()`
- struct `HostEntry`
- fn `add_alias()`
- fn `remove_alias()`
- struct `DnsServer`
- fn `set_priority()`
- fn `enable()`
- fn `disable()`
- struct `NetworkConfigState`
- struct `NetworkConfigManager`
- fn `save()`
- fn `add_interface()`
- fn `remove_interface()`
- fn `get_interface()`
- fn `get_interface_mut()`
- fn `list_interfaces()`
- fn `list_interfaces_by_type()`
- fn `get_default_interface()`
- fn `set_default_interface()`
- fn `add_host()`
- fn `remove_host()`
- fn `get_host()`
- fn `list_hosts()`
- fn `get_dns_server()`
