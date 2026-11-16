# SigmaOS-ad

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** rust

This repository is currently a minimal no_std component identity scaffold. Its library exposes a Component named SigmaOS-ad.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-ad

## API surface

- struct `ADObject`
- struct `ADUser`
- struct `ADGroup`
- struct `ADDomain`
- struct `Subnet`
- struct `ADService`
- struct `ADStatistics`
- struct `ADExport`
- enum `ADObjectType`
- enum `GroupType`
- enum `GroupScope`
- enum `DomainMode`
- fn `add_user_to_group()`
- fn `create_computer()`
- fn `create_group()`
- fn `create_organizational_unit()`
- fn `create_user()`
- fn `export_data()`
- fn `get_all_objects()`
- fn `get_group_by_dn()`
- fn `get_group_by_name()`
- fn `get_group_members()`
- fn `get_object()`
- fn `get_objects_by_type()`
- fn `get_statistics()`
- fn `get_user_by_dn()`
- fn `get_user_by_username()`
- fn `get_user_groups()`
- fn `import_data()`
- fn `initialize()`
- fn `is_user_in_group()`
- fn `new()`
- fn `remove_user_from_group()`
- fn `search_groups()`
- fn `search_users()`
