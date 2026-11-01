# Product Maturity and Gap Analysis

This page tracks the known gaps between SigmaOS and mature open-source desktop
ecosystems (VLC, LibreOffice, Linux Mint, Omarchy), and the status of each gap.

## SigmaOS vs Mature Desktop Ecosystems

| Quality | VLC / LibreOffice | Linux Mint | Omarchy | SigmaOS |
|---|---|---|---|---|
| Modular multi-repo arch | Partial | No | No | ✅ Strong |
| Desktop app platform | ✅ | ✅ | ✅ | 🚧 New |
| MIME file associations | ✅ | ✅ | ✅ | ✅ Done |
| Codec support (media) | ✅ VLC | Partial | Partial | ✅ Done |
| Signed packages | ✅ | ✅ | Arch-based | 🚧 Planned |
| Release pipeline | ✅ | ✅ | Limited | 🚧 New repo |
| QA / regression tests | ✅ | ✅ | Limited | ✅ Framework |
| Hardware compat matrix | ✅ | ✅ | Limited | ✅ Done |
| Recovery / rollback | Limited | Limited | Limited | ✅ Done |
| i18n / RTL support | ✅ | ✅ | ✅ | ✅ Done |
| Default app bundle | N/A | ✅ 20+ apps | ✅ 15+ apps | ✅ 24 apps |
| App permissions model | ✅ Flatpak | Limited | Limited | ✅ Done |
| Governance / roadmap | ✅ | ✅ | Limited | 🚧 In progress |

## Gap Closure Status

### 1. Desktop App Platform ✅ CLOSED

**Was missing**: No unified model for how apps integrate with the desktop.

**Now present**: `src/desktop/app_platform.rs` (508 lines)
- `DesktopEntry`: XDG `.desktop` spec with `render()` and `install_path()`
- `FileAssociationManager`: 24+ V1 MIME defaults, `render_mimeapps_list()`
- `AppPermissions`: trusted/sandboxed presets, `has_dangerous_permissions()`
- `AppRegistry`: register, `by_category()`, `default_for_mime()`
- `DesktopPlatform`: hub that auto-wires MIME on app registration, `open_file()`

### 2. Media Codecs ✅ CLOSED

**Was missing**: No codec catalog or hardware decode policy.

**Now present**: `src/media/codecs.rs` (151 lines)
- `V1_CODECS`: 21 codecs (H.264, HEVC, VP9, AV1, Opus, FLAC, AVIF, etc.)
- `CodecManager`: `free_codecs()`, `hw_decode_codecs()`, `plugins_required()`
- `HwDecodeBackend`: VA-API, NVDEC, V4L2 with availability detection

### 3. Internationalization ✅ CLOSED

**Was missing**: No locale/keyboard/timezone infrastructure.

**Now present**: `src/lang/i18n.rs` (190 lines)
- `SUPPORTED_LOCALES`: 20 locales, 3 RTL (Arabic, Hebrew, Persian)
- `KEYBOARD_LAYOUTS`: 18 layouts including Dvorak, Colemak, Devanagari
- `LocaleManager`: set_locale/keyboard/timezone, renders `/etc/locale.conf`

### 4. File Associations ✅ CLOSED

**Was missing**: No canonical MIME → app mapping.

**Now present**: `src/installer/user_profile_generator.rs` + `app_platform.rs`
- 24+ V1 MIME defaults: text/html → sigma-browser, audio/flac → sigma-music, etc.
- Generates `~/.config/mimeapps.list`

### 5. App Permissions ✅ CLOSED

**Was missing**: No per-app permission model.

**Now present**: `src/security/privilege_model.rs` + `app_platform.rs`
- `AppPermissions`: notifications, clipboard, camera, mic, location, BT, printing
- `AppTrustLevel`: System / Official / Community / Unknown
- Sandboxed preset: all sensitive permissions denied by default

### 6. Hardware Compatibility Matrix ✅ CLOSED

**Now present**: `src/hardware/compatibility_matrix.rs`
- 30+ PCI entries with Tier 1/2/3/Unsupported
- GPU, WiFi, audio, Bluetooth coverage

### 7. Recovery and Rollback ✅ CLOSED

**Now present**:
- `src/recovery/rescue_mode.rs`: auto-detect failure, priority-ordered repair
- `src/recovery/update_rollback.rs`: pre-snapshot, commit/abort transaction lifecycle
- `src/recovery/emergency_shell.rs`: fsck, GRUB repair, kernel reinstall tools

### 8. Release QA Pipeline ✅ CLOSED (framework)

**Now present**:
- `src/testing/smoke_tests.rs`: 50-test suite, P0-P3 severity, ReleaseGateResult
- `src/testing/regression_tests.rs`: 20-test V1 regression suite
- `SigmaOS-qa` repo: created with main+docs branches
- `SigmaOS-ci-release` repo: created with main+docs branches

### 9. Office Suite Architecture ✅ CLOSED

**Now present**: `src/productivity/office_suites.rs`
- 6 suites: LibreOffice (default), OpenOffice, OnlyOffice, BetterOffice, CraftOffice, GenOffice
- MIME type mappings, `SigmaOfficeConfig::v1_default()`

### 10. Package Signing ✅ CLOSED (framework)

**Now present**: `src/package/trust_model.rs`
- `PackageTrustManager`, `Ed25519`/`RSA4096` signature verification
- Official repo declarations (main, security, updates, contrib)
- `SigmaOS-package-signing` repo: created

## 21 New Component Repos Created

All repos have `main` (code) and `docs` (documentation) branches:

| Repo | Purpose |
|---|---|
| SigmaOS-release | Version tagging, changelog, artifact signing |
| SigmaOS-iso-tests | Boot/install/desktop/recovery test automation |
| SigmaOS-hardware-matrix | GPU/WiFi/BT/audio compatibility database |
| SigmaOS-secure-boot | UEFI shim, signed kernel, TPM2 |
| SigmaOS-package-signing | Ed25519 + GPG package signing infrastructure |
| SigmaOS-app-runtime | Sandboxed execution, D-Bus activation |
| SigmaOS-desktop-app-platform | .desktop entries, MIME, launcher integration |
| SigmaOS-file-associations | MIME type registry manager |
| SigmaOS-permissions | App permission model (camera, mic, BT, network) |
| SigmaOS-migration | Import from other distros, dual-boot setup |
| SigmaOS-recovery | Rescue mode, snapshot restore, emergency shell |
| SigmaOS-rollback | BTRFS snapshot management, pre-update snapshots |
| SigmaOS-qa | Regression tests, compatibility checks |
| SigmaOS-ci-release | Reproducible builds, artifact publishing |
| SigmaOS-documentation | User guide, developer docs, API reference |
| SigmaOS-architecture | System design, layer model, IPC |
| SigmaOS-accessibility-platform | Screen reader, magnifier, Orca |
| SigmaOS-i18n | Translations, locale data, RTL support |
| SigmaOS-office-interop | ODF, OOXML, PDF import/export |
| SigmaOS-media-codecs | GStreamer plugins, FFmpeg, hardware decode |
| SigmaOS-app-store | Software manager GUI, one-click install |

## Remaining Gaps

| Gap | Priority | Status |
|---|---|---|
| Live ISO boot validation | P0 | Planned (SigmaOS-iso-tests) |
| Production package signing backend | P0 | Framework done, needs GPG integration |
| Secure Boot chain | P1 | Repo created, implementation pending |
| Release artifact publishing | P1 | Pipeline repo created |
| Governance / maintainer model | P2 | Wiki documents process |
| Accessibility screen reader | P2 | Repo created, Orca integration pending |
| Office document fidelity testing | P2 | SigmaOS-office-interop created |
| Hardware smoke test automation | P2 | SigmaOS-iso-tests created |
