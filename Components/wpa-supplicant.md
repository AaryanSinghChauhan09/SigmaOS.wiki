# SigmaOS-wpa-supplicant

**Engine:** `wireless_daemon`  
**Category:** Networking  
**Language:** unknown

SigmaOS Wi-Fi supplicant integration — WPA/WPA2/WPA3 client management (Networking)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-wpa-supplicant

## API surface

- enum `SecurityProtocol`
- fn `as_str()`
- fn `is_enterprise()`
- fn `is_psk()`
- enum `EapMethod`
- enum `Phase2Method`
- struct `NetworkConfig`
- fn `new()`
- fn `wpa2_psk()`
- fn `open()`
- fn `enterprise_peap()`
- fn `validate()`
- enum `WifiState`
- fn `is_connected()`
- struct `WifiNetwork`
- fn `signal_quality()`
- struct `WifiStatus`
- struct `WpaSupplicant`
- fn `interface()`
- fn `add_network()`
- fn `remove_network()`
- fn `list_networks()`
- fn `select_best_network()`
- fn `connect()`
- fn `mark_connected()`
- fn `disconnect()`
- fn `mark_failed()`
- fn `update_scan_results()`
- fn `scanned_networks()`
- fn `best_scanned()`
- fn `status()`
- fn `generate_config()`
- enum `ConfigError`
- struct `Component`
- fn `supplicant()`
