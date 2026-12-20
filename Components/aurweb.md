# SigmaOS-aurweb

**Engine:** `package_helper`  
**Category:** Package Management  
**Language:** rust

No GitHub description is set; component scope remains unclassified.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-aurweb

## API surface

- enum `RpcType`
- struct `RpcSearch`
- struct `RpcInfo`
- struct `RpcResult`
- fn `info_response()`
- fn `search_response()`
- fn `search_packages()`
- enum `AurError`
- fn `package_to_json()`
- fn `package_from_json()`
- fn `save_store()`
- fn `load_store()`
- fn `default_store_path()`
- struct `PackageFlag`
- enum `PackageState`
- struct `AurPackage`
- fn `new()`
- fn `maintainer_names()`
- fn `is_orphan()`
- enum `UserType`
- struct `User`
- struct `AurStore`
- fn `add()`
- fn `all()`
- fn `get()`
- struct `RpcResponse`
- fn `handle_rpc()`
- fn `serve()`
