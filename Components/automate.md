# SigmaOS-automate

**Engine:** `automate`  
**Category:** Utilities  
**Language:** shell

Task automation engine (hooks, rules, schedules)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-automate

## API surface

- enum `AutomateError`
- enum `Trigger`
- enum `Action`
- struct `AutomationRule`
- fn `new()`
- fn `with_priority()`
- fn `add_action()`
- struct `AutomateEngine`
- fn `register_rule()`
- fn `trigger_event()`
- fn `rules()`
- fn `save_to()`
- fn `load_from()`
- fn `history()`
