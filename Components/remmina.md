# SigmaOS-remmina

**Engine:** `remote_desktop`  
**Category:** Remote Access  
**Language:** rust

No GitHub description is set; component scope remains unclassified.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-remmina

## API surface

- struct `ConnConfig`
- struct `ConnInfo`
- struct `Connection`
- struct `ManagerOptions`
- struct `ManagerStatistics`
- struct `RemminaManager`
- struct `ManagerExport`
- struct `Options`
- struct `ProfileInfo`
- struct `Profile`
- struct `ProtocolInfo`
- struct `Protocol`
- struct `SessionStats`
- struct `RemoteSession`
- struct `Model`
- enum `ConnState`
- enum `Mode`
- enum `ProfileKind`
- enum `ProfileState`
- enum `ProtocolKind`
- enum `ProtocolState`
- enum `SessionState`
- enum `SessionKind`
- fn `activate()`
- fn `activate_protocol()`
- fn `add_connection()`
- fn `add_connection_to_profile()`
- fn `add_profile()`
- fn `add_protocol()`
- fn `add_recv()`
- fn `add_sent()`
- fn `connect()`
- fn `deactivate()`
- fn `deactivate_protocol()`
- fn `default_port()`
- fn `disable()`
- fn `disconnect()`
- fn `disconnect_session()`
- fn `enable()`
- fn `export_data()`
- fn `fail()`
- fn `finish_connecting()`
- fn `get_active_profiles()`
- fn `get_active_sessions()`
- fn `get_age_seconds()`
- fn `get_connected_connections()`
- fn `get_connection()`
- fn `get_connection_count()`
