# SigmaOS-firewall-manager

**Engine:** `sysadmin`  
**Category:** System Services  
**Language:** unknown

Firewall manager component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-firewall-manager

## API surface

- enum `FirewallError`
- enum `RuleAction`
- enum `Protocol`
- enum `Direction`
- struct `FirewallRule`
- fn `new()`
- fn `set_description()`
- fn `set_priority()`
- struct `FirewallManager`
- fn `save()`
- fn `add_rule()`
- fn `remove_rule()`
- fn `get_rule()`
- fn `set_rule_enabled()`
- fn `list_rules()`
- fn `evaluate()`
- fn `set_default_policy()`
- fn `add_zone()`
- fn `list_zones()`
- fn `enabled_rule_count()`
