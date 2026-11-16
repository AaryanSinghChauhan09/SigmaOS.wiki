# SigmaOS-wpa-supplicant

**Engine:** `wireless_daemon`  
**Category:** Networking  
**Language:** unknown

GitHub repository has no published branch; component scope remains unclassified.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-wpa-supplicant

## API surface

- struct `NetworkConfig`
- struct `WifiNetwork`
- struct `WifiStatus`
- struct `WpaSupplicant`
- struct `Component`
- enum `SecurityProtocol`
- enum `EapMethod`
- enum `Phase2Method`
- enum `WifiState`
- enum `ConfigError`
- fn `add_network()`
- fn `as_str()`
- fn `best_scanned()`
- fn `connect()`
- fn `disconnect()`
- fn `enterprise_peap()`
- fn `generate_config()`
- fn `interface()`
- fn `is_connected()`
- fn `is_enterprise()`
- fn `is_psk()`
- fn `list_networks()`
- fn `mark_connected()`
- fn `mark_failed()`
- fn `new()`
- fn `open()`
- fn `remove_network()`
- fn `scanned_networks()`
- fn `select_best_network()`
- fn `signal_quality()`
- fn `status()`
- fn `supplicant()`
- fn `update_scan_results()`
- fn `validate()`
- fn `wpa2_psk()`
