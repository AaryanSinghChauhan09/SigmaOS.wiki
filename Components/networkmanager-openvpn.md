# SigmaOS-networkmanager-openvpn

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS SigmaOS-networkmanager-openvpn component

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-networkmanager-openvpn

## API surface

- struct `OpenVpnConfig`
- struct `VpnConnection`
- struct `OpenVpnManager`
- enum `VpnType`
- enum `Cipher`
- enum `AuthType`
- enum `VpnState`
- enum `VpnError`
- fn `active_connections()`
- fn `add_traffic()`
- fn `any_connected()`
- fn `as_str()`
- fn `connect()`
- fn `connect_with_config()`
- fn `delete_profile()`
- fn `disconnect()`
- fn `get_connection()`
- fn `is_active()`
- fn `is_connected()`
- fn `list_connections()`
- fn `list_profiles()`
- fn `load_profile()`
- fn `new()`
- fn `save_profile()`
- fn `to_config()`
- fn `total_bytes()`
- fn `uptime_seconds()`
- fn `validate()`
