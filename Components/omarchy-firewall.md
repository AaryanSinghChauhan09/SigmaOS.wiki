# SigmaOS-omarchy-firewall

**Engine:** `firewall`  
**Category:** Utilities  
**Language:** `rust`

Firewall Configuration for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-firewall

## API surface

- struct `FirewallRule`
- struct `Packet`
- struct `OmarchyFirewall`
- enum `Direction`
- enum `Action`
- enum `Protocol`
- enum `DefaultPolicy`
- enum `FirewallError`
- enum `Verdict`
- fn `label()`
- fn `parse_port_range()`
- fn `new()`
- fn `matches()`
- fn `set_enabled()`
- fn `is_enabled()`
- fn `set_default()`
- fn `default_policy()`
- fn `add_rule()`
- fn `allow()`
- fn `deny()`
- fn `delete()`
- fn `set_rule_enabled()`
- fn `rule()`
- fn `rules()`
- fn `evaluate()`
- fn `check()`
- fn `rule_line()`
- fn `save_to()`
- fn `load_from()`
- fn `state_path()`
- fn `status_line()`
- fn `numbered_status()`
