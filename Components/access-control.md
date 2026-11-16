# SigmaOS-access-control

**Engine:** `configurator`  
**Category:** System Services  
**Language:** rust

This repository is currently a minimal no_std component scaffold. Its library exposes a Component value with the fixed name SigmaOS-access-control.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-access-control

## API surface

- struct `AccessControlEntry`
- struct `AccessControlPolicy`
- struct `AccessControlManager`
- struct `AccessControlStatistics`
- struct `AccessControlExport`
- enum `AccessControlType`
- enum `Permission`
- enum `SubjectType`
- fn `add_entry_to_policy()`
- fn `add_policy()`
- fn `add_resource_entry()`
- fn `check_access()`
- fn `deny_permission()`
- fn `export_data()`
- fn `get_all_policies()`
- fn `get_policy()`
- fn `get_policy_mut()`
- fn `get_resource_entries()`
- fn `get_statistics()`
- fn `grant_permission()`
- fn `import_data()`
- fn `initialize()`
- fn `new()`
- fn `remove_entry_from_policy()`
- fn `remove_policy()`
- fn `revoke_permission()`
