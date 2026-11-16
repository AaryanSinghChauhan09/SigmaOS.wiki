# SigmaOS-firewall

**Engine:** `firewall`  
**Category:** Security  
**Language:** rust

Reusable firewall rule, chain, NAT, and connection-tracking policy models; no host rules are applied by this crate

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-firewall

## API surface

- struct `Packet`
- struct `Match`
- struct `Rule`
- struct `Chain`
- struct `Firewall`
- enum `Direction`
- enum `ConnState`
- enum `Target`
- enum `RejectType`
- enum `BuiltinChain`
- enum `Table`
- enum `Verdict`
- enum `FwError`
- fn `accept_all()`
- fn `accept_established()`
- fn `add_rule()`
- fn `allow_tcp_port()`
- fn `chains()`
- fn `drop_all()`
- fn `drop_invalid()`
- fn `ensure_chain()`
- fn `evaluate()`
- fn `match_clause()`
- fn `new()`
- fn `parse()`
