# SigmaOS-omarchy-power-profiles

**Engine:** `power_profiles`  
**Category:** Utilities  
**Language:** `rust`

Power Profiles for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-power-profiles

## API surface

- struct `Profile`
- struct `HostBackend`
- struct `FakeBackend`
- struct `OmarchyPowerProfiles`
- enum `Governor`
- enum `Trigger`
- enum `PowerSource`
- enum `PowerError`
- trait `PowerBackend`
- fn `as_str()`
- fn `parse()`
- fn `new()`
- fn `add_profile()`
- fn `remove_profile()`
- fn `profiles()`
- fn `profile()`
- fn `apply()`
- fn `evaluate_triggers()`
- fn `set_trigger()`
- fn `status()`
- fn `save()`
- fn `load()`
- fn `default_path()`
