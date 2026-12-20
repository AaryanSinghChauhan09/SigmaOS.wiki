# SigmaOS-gnu-shepherd

**Engine:** `Rust`  
**Category:** Init System  
**Language:** 

GNU Shepherd init system compatibility layer with Guile-based configuration and provision-based dependencies

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-gnu-shepherd

## API surface

- fn `find_backend()`
- fn `run_backend()`
- enum `ServiceState`
- struct `Service`
- fn `parse_status()`
- struct `ServiceGraph`
- fn `add_requirement()`
- fn `closure()`
- fn `dependents()`
- fn `start_order()`
- fn `extract_requirements()`
