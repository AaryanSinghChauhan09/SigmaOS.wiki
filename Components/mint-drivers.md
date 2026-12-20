# SigmaOS-mint-drivers

**Engine:** `driver_manager`  
**Category:** Drivers & Hardware  
**Language:** shell

Driver manager component for SigmaOS inspired by Linux Mint drivers

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-mint-drivers

## API surface

- struct `Driver`
- enum `MatchRule`
- fn `parse()`
- struct `Device`
- fn `matches()`
- fn `matching_drivers()`
- fn `glob_match()`
- fn `matches_device()`
- struct `Registry`
- fn `add()`
- fn `for_device()`
- fn `install_plan()`
- fn `status()`
- fn `parse_registry()`
- fn `find_backend()`
- fn `run_backend()`
