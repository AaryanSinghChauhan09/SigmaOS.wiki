# SigmaOS-Node.js-Binary

**Engine:** `node_binary`  
**Category:** Developer Tools  
**Language:** shell

Node.js binary distribution manager — version resolution (.nvmrc/.node-version/engines), official dist URLs, local store, SHA-256 verification

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-Node.js-Binary

## API surface

- enum `Platform`
- fn `asset_tag()`
- fn `archive_ext()`
- struct `DistFile`
- struct `DistLayout`
- fn `release_dir()`
- fn `archive()`
- fn `shasums()`
- fn `signature()`
- fn `default_root()`
- enum `StoreError`
- struct `InstallPlan`
- struct `NodeStore`
- fn `new()`
- fn `at_default()`
- fn `root()`
- fn `version_dir()`
- fn `node_bin()`
- fn `current_link()`
- fn `installed()`
- fn `is_installed()`
- fn `plan()`
- fn `verify_checksum()`
- fn `activate()`
- struct `NodeVersion`
- enum `VersionError`
- fn `parse()`
- fn `tag()`
- fn `resolve()`
- enum `VersionFile`
- fn `detect()`
- fn `engines_node_from_package_json()`
