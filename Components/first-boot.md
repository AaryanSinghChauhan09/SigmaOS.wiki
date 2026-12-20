# SigmaOS-first-boot

**Engine:** `boot`  
**Category:** Boot  
**Language:** rust

SigmaOS Post-Installation & First-Boot Wizard

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-first-boot

## API surface

- enum `WizardError`
- enum `Step`
- fn `id()`
- fn `all()`
- struct `Answers`
- enum `SetupAction`
- fn `actions()`
- trait `Prompter`
- struct `Wizard`
- fn `new()`
- fn `with_default()`
- fn `run()`
- enum `PlanError`
- struct `Plan`
- fn `add_step()`
- fn `len()`
- fn `is_empty()`
- fn `validate()`
- struct `Component`
- fn `name()`
