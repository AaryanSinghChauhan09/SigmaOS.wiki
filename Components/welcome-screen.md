# SigmaOS-welcome-screen

**Engine:** `welcome`  
**Category:** Utilities  
**Language:** shell

First-run welcome screen

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-welcome-screen

## API surface

- enum `OnboardingStep`
- enum `WizardState`
- struct `WelcomeWizard`
- fn `new()`
- fn `start()`
- fn `next_step()`
- fn `skip_step()`
- fn `select_language()`
- fn `select_theme()`
- fn `set_username()`
- fn `set_hostname()`
- fn `is_completed()`
- fn `current_step()`
- fn `state()`
- fn `steps_completed()`
- fn `selected_language()`
- fn `selected_theme()`
- fn `username()`
- fn `hostname()`
- fn `reset()`
- fn `snapshot()`
- fn `restore()`
- struct `WizardSnapshot`
