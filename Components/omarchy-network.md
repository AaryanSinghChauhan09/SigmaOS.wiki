# SigmaOS-omarchy-network

**Engine:** `network_manager`  
**Category:** Network  
**Language:** `rust`

Network manager for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-network

## API surface

- struct `NetDevice`
- struct `WifiNetwork`
- struct `ConnectionProfile`
- struct `OmarchyNetwork`
- enum `DeviceKind`
- enum `DeviceState`
- enum `Security`
- enum `NetworkError`
- fn `label()`
- fn `new()`
- fn `add_device()`
- fn `device()`
- fn `devices()`
- fn `wifi_device()`
- fn `scan_seen()`
- fn `wifi_networks()`
- fn `connect_wifi()`
- fn `connect_ethernet()`
- fn `disconnect()`
- fn `set_autoconnect()`
- fn `device_line()`
- fn `wifi_line()`
- fn `save_to()`
- fn `load_from()`
- fn `state_path()`
- fn `status_line()`
