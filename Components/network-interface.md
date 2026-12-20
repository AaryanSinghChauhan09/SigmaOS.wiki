# SigmaOS-network-interface

**Engine:** `net_core`  
**Category:** Network  
**Language:** unknown

Network interface component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-network-interface

## API surface

- fn `ip_bin()`
- fn `ip()`
- struct `Link`
- fn `parse_br_links()`
- struct `AddrEntry`
- fn `parse_br_addrs()`
- struct `Route`
- fn `parse_routes()`
- fn `list_links()`
- fn `list_addrs()`
- fn `list_routes()`
- fn `link_set()`
- fn `addr_add()`
- fn `addr_del()`
- fn `link_set_mac()`
- enum `InterfaceState`
- struct `NetworkInterface`
- fn `new()`
- fn `with_state()`
- fn `with_mtu()`
- struct `SigmaNIC`
- fn `start()`
- fn `stop()`
- fn `is_running()`
- fn `add_interface()`
- fn `remove_interface()`
- fn `bring_up()`
- fn `bring_down()`
- fn `set_mtu()`
- fn `get_interface()`
- fn `list_interfaces()`
- fn `list_by_state()`
- fn `interface_count()`
- fn `nic_stats()`
- fn `init_sigmanic()`
- fn `get_sigmanic()`
- fn `bring_up_interface()`
