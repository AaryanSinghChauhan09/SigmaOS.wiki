# SigmaOS-setup

**Engine:** `setup`  
**Category:** Utilities  
**Language:** shell

Post-install setup (omamac-style)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-setup

## API surface

- enum `SetupStepStatus`
- struct `SetupStep`
- struct `SetupWizard`
- struct `SigmaSetupManager`
- fn `new()`
- fn `add_wizard()`
- fn `get_wizards()`
- fn `get_wizard()`
- fn `start_step()`
- fn `complete_step()`
- fn `get_pending_steps()`
- enum `SetupStep`
- struct `SetupAssistant`
- fn `advance()`
