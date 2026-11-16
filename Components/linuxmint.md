# SigmaOS-linuxmint

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** rust

SigmaOS Linux Mint compatibility and integration layer

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-linuxmint

## API surface

- struct `LanPeer`
- struct `TransferRequest`
- struct `LanWarpEngine`
- struct `RequestIncoming`
- struct `ThingyEntry`
- struct `ThingyRecentDocs`
- struct `Webapp`
- struct `WebappManager`
- struct `MintUpgradeEngine`
- struct `DebPackage`
- struct `CaptainInstaller`
- struct `IptvProvider`
- struct `TvChannel`
- struct `HypnotixIptvPlayer`
- struct `RenameConflict`
- struct `BulkyRenamer`
- struct `RenamedFile`
- struct `MintNannyFilter`
- struct `WelcomeStep`
- struct `MintWelcomeFlow`
- enum `IsolationMode`
- enum `TransferOutcome`
- enum `ThingyKind`
- enum `WebEngineKind`
- enum `MintUpgradePhase`
- enum `CaptainSource`
- enum `ProviderType`
- enum `RenameRule`
- enum `NannyDecision`
- enum `FsFormat`
- enum `AppTheme`
- enum `SessionControlAction`
- enum `PartitionScheme`
- fn `add()`
- fn `add_bookmark()`
- fn `add_context_action()`
- fn `add_dictionary()`
- fn `add_file()`
- fn `add_mirror()`
- fn `add_package()`
- fn `add_provider()`
- fn `add_rule()`
- fn `add_webapp()`
- fn `allow()`
- fn `app_count()`
- fn `block()`
- fn `cache_thumbnail()`
- fn `channels_by_country()`
- fn `create_note()`
- fn `default_mint()`
- fn `discover_peer()`
- fn `effective_theme()`
- fn `evaluate()`
- fn `exclude_path()`
- fn `execute()`
- fn `execute_backup()`
- fn `execute_session_action()`
- fn `execute_upgrade()`
