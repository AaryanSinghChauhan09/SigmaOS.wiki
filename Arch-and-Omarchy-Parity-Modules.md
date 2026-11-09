# Arch & Omarchy Parity Modules

Native Rust implementations of Arch Linux pacman-contrib/devtools utilities and Omarchy user-facing tools, added to SigmaOS under `src/sigpkg/pacman_contrib.rs` and `src/omarchy/mod.rs`.

## pacman-contrib parity (`src/sigpkg/pacman_contrib.rs`)

| Utility | SigmaOS type | Coverage |
| --- | --- | --- |
| paccache | `PacCacheTrimmer` | version-aware cache pruning |
| pacdiff | `PacDiffConfigResolver` | .pacnew/.pacsave 3-way merge |
| checkupdates | `CheckUpdatesEngine` | ALPM version compare (epoch/pkgrel) |
| paclist | `PacListRepoFilter` | repo filtering |
| updpkgsums | `UpdPkgSumsGenerator` | PKGBUILD sha256sums rewrite |
| paclog | `PacLogAuditor` | pacman.log parsing |
| pacfiles / pacman -Qo/-Ql | `PacFilesDb` | file ownership + dir-prefix resolution |
| paccheck / pacman -Qk | `PacCheckVerifier` | sha256/size integrity verification |
| pacreport | `PacReportAnalyzer` | unrequired optdepends, orphans, disk usage |
| pkgfile / pacman -F | `PkgFileSearcher` | exact + glob file search |
| pacman -Fy / pkgfile -u | `SyncFileDbManager` | sync file-db refresh/merge |
| pacman -Qi/-Si | `PacmanQueryFormatter` | aligned query output |
| pactree | `PacTreeRenderer` | recursive trees, reverse mode, cycle marks |
| expac | `ExpacFormatter` | %-token format strings |
| pacgraph / pactree --graph | `PacGraphRenderer` | Graphviz DOT output |
| yay -Y --devel | `DevelUpdateChecker` | VCS revision diff detection |
| pacnews | `PacNewsParser` | news feed parsing |
| pacman -D / -Qe / -Qd | `PacmanDbMarker` | explicit/deps marking |
| checkpkg | `CheckpkgEngine` | PKGBUILD lint rules |
| makechrootpkg / extra-x86_64-build | `MakechrootpkgOrchestrator` | clean-chroot build stages + trap cleanup |
| repo-add / repo-remove | `RepoDbManager` | local repo db management |

## Omarchy parity (`src/omarchy/mod.rs`)

| Command | SigmaOS type | Coverage |
| --- | --- | --- |
| omarchy-theme-set | `ThemeFileParser`, `OmarchyThemeSetEngine` | .theme files → GTK/Qt/Hyprland/ghostty/quickshell writes |
| omarchy-update | `OmarchyUpdateOrchestrator` | mirrors → pacman -Syu → AUR/devel → paccache → reboot check |
| omarchy-menu (walker/elephant) | `OmarchyMenu` | fuzzy subsequence scoring, categories |
| omarchy-toggle-* | `OmarchyToggleEngine` | dark/light, animations, nightlight, mic, bt, wifi |
| omarchy-disk-speed-test | `OmarchyDiskSpeedTest` | fio pass generation + MiB/s/IOPS report |
| omarchy dev env | `OmarchyDevEnvInstaller` | base/rust/node/python/go pacman+AUR plans |
| omarchy-refresh-* | `OmarchyRefreshRegistry` | refresh command catalog + session gating |
| omarchy power menu | `OmarchyPowerMenu` | shutdown/reboot/suspend/lock + confirm gating |
| omarchy-launch-* | `OmarchyAppLauncher` | curated apps, terminal wrapping |
| omarchy-migrate-from-* | `OmarchyMigrationHelper` | macOS/Windows/Linux step lists |
| hypridle/hyprlock | `OmarchyIdleLockConfig` | idle listener + lock config rendering |

## Orphan module wiring

`omarchy_bar`, `omarchy_overlay`, `omarchy_plugin`, `quickshell`, `wallpaper_palette`, and `theming::omarchy_theme_suite` were previously unreferenced files; they are now declared in `src/lib.rs` / `src/theming/mod.rs` and compile into the crate.

## Testing

- pacman-contrib suite: 36 unit tests (`rustc --test` standalone harness)
- omarchy suite: 12 unit tests
- `cargo check --lib` clean on `main`

## Security fix (commit 52e5a221fe)

`sigpkg::https_mirror_client` previously verified mirror downloads against a stub SHA-256 that always returned zeroed digests. It now uses `crypto::primitives::sha256_hash`, closing a checksum-verification bypass flagged in the component audit.

## Package signing (commit 1dad34499a)

`sigpkg::CryptoVerifier` now supports real HMAC-SHA256 package signatures via `register_signing_key`. Previously `verify_signature` unconditionally returned true — any signature passed for a trusted key name. With registered keys, signatures are verified with constant-time comparison; without keys, legacy behavior is preserved for compatibility. This is the first step toward closing the audit's "package signing lacks cryptographic backend" gap — asymmetric signatures (Ed25519) and boot-chain verification remain.

## Ed25519 package signatures (commit b853810cd3)

`sigpkg::ed25519` adds RFC 8032 Ed25519 signing/verification via `ed25519-dalek` (first non-thiserror dependency). `Ed25519Signer::from_seed`, `sign`, `verify`, `sign_with_seed`; verified against the RFC 8032 TEST 1 vector (public key + signature match exactly). This is the asymmetric primitive needed for real package signing — the earlier HMAC-SHA256 path in `CryptoVerifier` remains for symmetric repo-metadata checks.

## Ed25519 verifier integration (commit 1835475da5)

`CryptoVerifier` now has `trusted_ed25519_keys`, `register_ed25519_key(name, pubkey)`, and `verify_ed25519_signature(key, sig, data)` — real asymmetric package-signature verification with no secret material on the verifier side. Test covers valid sig, tampered payload, untrusted key, truncated sig, and cross-signer forgery.

## Signed repo-add (commit bf0f9d6a48)

`SovereignDbscriptsEngine::repo_add_signed` verifies the hex-encoded Ed25519 signature over the canonical `name-version-sha256` payload via `CryptoVerifier`'s trust store before accepting a `RepoDbPackageEntry` — unsigned, malformed, or forged entries are rejected. `signing_payload()` defines covered bytes. Test covers untrusted key, valid sig, tampered version, malformed hex.

## Secure boot + db-update Ed25519 (commit 5db4d9e57e)

`SecureBootVerifier` gains `ed25519_db` + `enroll_ed25519_key` + `verify_kernel_signature_ed25519` — real RFC 8032 kernel signature verification with dbx revocation (legacy `[u8;64]` db path remains `VerifierUnavailable` pending a PQ backend). `SovereignDbscriptsEngine::db_update_signed` enforces per-entry Ed25519 signatures on bulk repo updates, returning accepted/rejected counts.

## pacman-key parity (commit 5380000a56)

`PacmanKeyring`/`PacmanKey` in pacman_contrib manage trusted Ed25519 package-signing keys: add/remove/list, trust levels (ultimate/full/marginal/never), `verify_package`/`verify_package_hex` returning the signing fingerprint. Skips `never`-trust keys.

## pacman-key populate/refresh (latest)

`PacmanKeyring::populate` bulk-imports keys (`pacman-key --populate`), `default_keyservers` lists HKP endpoints, `refresh_plan` emits `--refresh-keys` commands.

## Signed package install (latest)

`PacmanDatabase::install_package_signed` verifies Ed25519 signatures over `name-version` via `PacmanKeyring` before installing — unsigned/untrusted packages refused.

## namcap parity (latest)

`NamcapEngine` lints built-package contents: path traversal, /etc files missing from backup, unstripped binaries, empty files, missing docs, empty packages — severity-ranked findings with summarize().
