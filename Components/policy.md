# SigmaOS-policy

**Engine:** `meta_concept`  
**Category:** Documentation  
**Language:** rust

Consolidated into SigmaOS-polkit (archived duplicate).

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-policy

## API surface

- enum `PolicyDecision`
- struct `PolicyRule`
- fn `new()`
- struct `PolicyEngine`
- fn `add_rule()`
- fn `evaluate()`
- fn `rule_count()`
- enum `ComponentError`
- enum `ServiceStatus`
- struct `Service`
- fn `start()`
- fn `stop()`
- fn `is_running()`
- fn `config()`
- trait `Component`
- struct `PolicyComponent`
- struct `Config`
- fn `validate()`
- fn `from_file()`
- fn `to_file()`
