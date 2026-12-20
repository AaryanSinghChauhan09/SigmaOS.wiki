# SigmaOS-ad

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** rust

Provides Active Directory functionality for identity management, including users, groups, organizational units, and domain services.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-ad

## API surface

- enum `ADObjectType`
- struct `ADObject`
- struct `ADUser`
- struct `ADGroup`
- enum `GroupType`
- enum `GroupScope`
- struct `ADDomain`
- struct `Subnet`
- enum `DomainMode`
- struct `ADService`
- struct `ADStatistics`
- fn `new()`
- fn `initialize()`
- fn `create_organizational_unit()`
- fn `create_user()`
- fn `create_group()`
- fn `create_computer()`
- fn `get_user_by_username()`
- fn `get_user_by_dn()`
- fn `get_group_by_name()`
- fn `get_group_by_dn()`
- fn `get_object()`
- fn `get_all_objects()`
- fn `get_objects_by_type()`
- fn `add_user_to_group()`
- fn `remove_user_from_group()`
- fn `get_user_groups()`
- fn `get_group_members()`
- fn `is_user_in_group()`
- fn `search_users()`
- fn `search_groups()`
- fn `get_statistics()`
- fn `export_data()`
- fn `import_data()`
- fn `save_to()`
- fn `load_from()`
- struct `ADExport`
