# SigmaOS-notifier-chains

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

Notification routing engine plus backend dispatch

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-notifier-chains

## API surface

- fn `find_backend()`
- fn `run_backend()`
- enum `Urgency`
- fn `parse()`
- struct `Notification`
- struct `RuleMatch`
- struct `RuleAction`
- struct `Rule`
- struct `Route`
- struct `RuleSet`
- fn `route()`
- enum `ParseError`
- fn `glob_match()`
