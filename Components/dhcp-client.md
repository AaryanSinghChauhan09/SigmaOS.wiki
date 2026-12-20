# SigmaOS-dhcp-client

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS SigmaOS-dhcp-client component

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-dhcp-client

## API surface

- enum `DhcpState`
- struct `DhcpLease`
- fn `new()`
- fn `with_dns_servers()`
- fn `with_lease_time()`
- fn `with_state()`
- struct `SigmaDHCP`
- fn `start()`
- fn `stop()`
- fn `is_running()`
- fn `add_lease()`
- fn `remove_lease()`
- fn `request_lease()`
- fn `release_lease()`
- fn `renew_lease()`
- fn `get_lease()`
- fn `list_leases()`
- fn `list_bound_leases()`
- fn `lease_count()`
- fn `dhcp_stats()`
- fn `init_sigmadhcp()`
- fn `get_sigmadhcp()`
- fn `request_dhcp_lease()`
- struct `DhcpReply`
- enum `DhcpError`
- struct `DhcpConfig`
- fn `to_json()`
- fn `from_json()`
