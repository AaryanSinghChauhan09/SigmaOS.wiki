# SigmaOS-wifi

**Engine:** `wifi_networking`  
**Category:** Network  
**Language:** rust

Wi-Fi device discovery, firmware lifecycle, interface control, and link events

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-wifi

## API surface

- enum `WifiError`
- enum `Security`
- struct `AccessPoint`
- fn `new()`
- fn `signal_quality()`
- enum `InterfaceState`
- struct `WifiInterface`
- fn `scan()`
- fn `scan_now()`
- fn `add_network()`
- fn `connect()`
- fn `disconnect()`
- fn `connected_ssid()`
- fn `ip_address()`
- struct `WifiManager`
- fn `add_interface()`
- fn `interface()`
- fn `interface_mut()`
- fn `interface_names()`
