# SigmaOS-apt

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** rust

Universal APT wrapper for SigmaOS. Reads system.toml [package_manager] and delegates to the system's apt-get while recording the installation in the SigmaOS solver DB. Supports apt-get install, remove, and search actions.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-apt

## API surface

- struct `SourceEntry`
- enum `SourceKind`
- enum `SourcesError`
- fn `parse_line()`
- fn `parse_list()`
- fn `parse_sources_deb822()`
- fn `load_dir()`
- fn `to_list_lines()`
- enum `AptError`
- struct `Package`
- struct `AptManager`
- fn `new()`
- fn `save()`
- fn `check_apt_available()`
- fn `install()`
- fn `install_local()`
- fn `inspect_local()`
- fn `remove()`
- fn `update()`
- fn `upgrade()`
- fn `search()`
- fn `info()`
- fn `list()`
- fn `files()`
- fn `clean()`
- fn `autoremove()`
- fn `check()`
- fn `get_package()`
- fn `list_tracked()`
- fn `simulate()`
- struct `SimStep`
- enum `SimAction`
- struct `SimulatedPlan`
- fn `installs()`
- fn `removals()`
- fn `parse_simulation()`
