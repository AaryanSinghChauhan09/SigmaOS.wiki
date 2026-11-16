# SigmaOS-team

**Engine:** `common_lib`  
**Category:** Network  
**Language:** rust

Linux team driver model: runners, ports, link-watch failover for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-team

## API surface

- struct `TeamPort`
- struct `TeamDevice`
- enum `Runner`
- enum `PortState`
- enum `TeamError`
- fn `add_port()`
- fn `egress_ports()`
- fn `eligible()`
- fn `new()`
- fn `parse()`
- fn `port_count()`
- fn `remove_port()`
- fn `running_count()`
- fn `select_port()`
- fn `set_link()`
