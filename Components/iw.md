# SigmaOS-iw

**Engine:** `wireless_tool`  
**Category:** Networking  
**Language:** rust

No GitHub description is set; component scope remains unclassified.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-iw

## API surface

- struct `ConnectionConfig`
- struct `Connection`
- struct `DeviceInfo`
- struct `DeviceCapabilities`
- struct `WirelessDevice`
- struct `ManagerOptions`
- struct `ManagerStatistics`
- struct `IwManager`
- struct `ManagerExport`
- struct `SignalInfo`
- struct `WirelessNetwork`
- struct `Options`
- struct `LinkStats`
- struct `StationStats`
- struct `StationInfo`
- struct `Iw`
- enum `ConnectionState`
- enum `DeviceState`
- enum `NetworkSecurity`
- enum `NetworkState`
- enum `Mode`
- fn `add_device()`
- fn `add_network()`
- fn `add_rx_dropped()`
- fn `add_tx_failed()`
- fn `add_tx_retries()`
- fn `connect()`
- fn `device_down()`
- fn `device_up()`
- fn `disconnect()`
- fn `down()`
- fn `export_data()`
- fn `fail()`
- fn `finish_connecting()`
- fn `finish_scan()`
- fn `get_active_connections()`
- fn `get_age_seconds()`
- fn `get_connected_devices()`
- fn `get_connected_networks()`
- fn `get_connection()`
- fn `get_connection_mut()`
- fn `get_connections_by_state()`
- fn `get_device()`
- fn `get_device_mut()`
- fn `get_devices_by_state()`
- fn `get_duration_seconds()`
