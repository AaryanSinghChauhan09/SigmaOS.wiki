# SigmaOS-pacman-hooks

**Engine:** `package_hooks`  
**Category:** Package Management  
**Language:** shell

Pacman hooks component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-pacman-hooks

## API surface

- enum `HookError`
- enum `Operation`
- fn `parse()`
- fn `fires_for()`
- enum `TriggerType`
- struct `HookTrigger`
- struct `HookAction`
- struct `Hook`
- fn `parse_hook_file()`
- fn `parse_hook_text()`
- fn `scan_hooks_dir()`
- struct `HookDir`
- fn `new()`
- fn `scan()`
- enum `TransactionEvent`
- fn `matches_trigger()`
- struct `PlannedExec`
- fn `plan_execution()`
