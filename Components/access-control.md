# SigmaOS-access-control

**Engine:** `configurator`  
**Category:** System Services  
**Language:** rust

This repository is currently a minimal no_std component scaffold. Its library exposes a Component value with the fixed name SigmaOS-access-control.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-access-control

## API surface

- enum `AccessControlType`
- enum `Permission`
- struct `AccessControlEntry`
- enum `SubjectType`
- struct `AccessControlPolicy`
- struct `AccessControlManager`
- fn `new()`
- fn `initialize()`
- fn `add_policy()`
- fn `remove_policy()`
- fn `get_policy()`
- fn `get_policy_mut()`
- fn `get_all_policies()`
- fn `add_entry_to_policy()`
- fn `remove_entry_from_policy()`
- fn `add_resource_entry()`
- fn `get_resource_entries()`
- fn `check_access()`
- fn `grant_permission()`
- fn `deny_permission()`
- fn `revoke_permission()`
- fn `get_statistics()`
- fn `export_data()`
- fn `import_data()`
- fn `save_to()`
- fn `load_from()`
- struct `AccessControlStatistics`
- struct `AccessControlExport`
