# SigmaOS-networkmanager-openvpn

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS SigmaOS-networkmanager-openvpn component

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-networkmanager-openvpn

## API surface

- enum `VpnType`
- fn `as_str()`
- enum `Cipher`
- enum `AuthType`
- enum `VpnState`
- fn `is_connected()`
- fn `is_active()`
- struct `OpenVpnConfig`
- fn `new()`
- fn `from_config()`
- fn `validate()`
- fn `to_config()`
- struct `VpnConnection`
- fn `connect()`
- fn `disconnect()`
- fn `uptime_seconds()`
- fn `total_bytes()`
- fn `add_traffic()`
- struct `OpenVpnManager`
- fn `save_profile()`
- fn `import_profile()`
- fn `load_profile()`
- fn `delete_profile()`
- fn `list_profiles()`
- fn `connect_with_config()`
- fn `get_connection()`
- fn `list_connections()`
- fn `active_connections()`
- fn `any_connected()`
- fn `save_to()`
- fn `load_from()`
- enum `VpnError`
