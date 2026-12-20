# SigmaOS-linux-arch

**Engine:** `messaging`  
**Category:** Messaging  
**Language:** rust

Linux Arch compatibility and tooling suite: pacman/libalpm descriptors, mkinitcpio hooks, archinstall profiles, contrib utilities, audit, namcap.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-linux-arch

## API surface

- enum `HookPhase`
- struct `InitramfsHook`
- struct `MkinitcpioConfig`
- fn `parse()`
- struct `MkinitcpioHookSolver`
- fn `standard()`
- fn `register()`
- fn `validate_and_order()`
- fn `detect_microcode_prepend()`
- fn `generate_init_script()`
- enum `Severity`
- struct `SecurityAdvisory`
- struct `ArchAuditScanner`
- struct `VulnerabilityReport`
- fn `new()`
- fn `add_advisory()`
- fn `audit()`
- struct `CachedPackageFile`
- struct `PacCache`
- fn `add_file()`
- fn `scan_candidates_for_removal()`
- struct `PendingUpdate`
- struct `CheckUpdates`
- fn `find_updates()`
- struct `MirrorEntry`
- struct `RankMirrors`
- fn `rank()`
- struct `PacTree`
- fn `dependency_tree()`
- struct `ArchPackageMeta`
- struct `PacmanBridge`
- fn `parse_desc()`
- enum `TagLevel`
- struct `LintTag`
- struct `NamcapLinter`
- fn `lint()`
- struct `AlpmVersion`
- fn `compare()`
- enum `DepOperator`
- struct `AlpmDependency`
