# Mint 27 / Debian-Derivative Parity & Gap Analysis

> **Last Updated:** 2026-12-25 | **Scope:** SigmaOS-native equivalents for the Mint 27 (`noble`/Debian-derived) package manifest, keeping strict **SigmaOS identity** in all code and user-facing outputs.

---

## 1. Verified Implemented & Tested SigmaOS Equivalents

| Benchmark Package | SigmaOS Component | Verified Test Suite (`cargo test --offline`) | Audit Status |
|---|---|---|---|
| `mintsources` / `repolib` | `SigmaOS-mintsources`, `SigmaOS-repoman` | `22/22` (`mintsources`), `2/2` (`repoman`) | `[PASS] compliant` |
| `mintnanny` | `SigmaOS-mintnanny` | `18/18` | `[PASS] compliant` |
| `mintbackup` | `SigmaOS-mintbackup` | `17/17` | `[PASS] compliant` |
| `mintupdate` / `mintupgrade` | `SigmaOS-mintupdate` (includes pinned-suite `plan_release_upgrade` + snapshot guard) | `15/15` | `[PASS] compliant` |
| `mintstick` | `SigmaOS-mintstick`, `SigmaOS-popsicle` | `12/12` (`mintstick`), `2/2` (`popsicle`) | `[PASS] compliant` |
| `mintlocale` | `SigmaOS-mintlocale` | `11/11` | `[PASS] compliant` |
| `mintdrivers` | `SigmaOS-mint-drivers`, `SigmaOS-nvidia-settings` | `9/9` (`mint-drivers`), `3/3` (`nvidia-settings`) | `[PASS] compliant` |
| `aptkit` | `SigmaOS-aptkit` | `8/8` | `[PASS] compliant` |
| `webapp-manager` | `SigmaOS-webapp-manager` | `6/6` | `[PASS] compliant` |
| `lightdm-settings` / `lightdm` | `SigmaOS-lightdm-settings`, `SigmaOS-lightdm` | `5/5` (`lightdm-settings`), `1/1` (`lightdm`) | `[PASS] compliant` |
| `cinnamon` | `SigmaOS-cinnamon` (`5/5`), `SigmaOS-cinnamon-menus` (`9/9`), `SigmaOS-cinnamon-desktop` (`6/6`), `SigmaOS-cinnamon-control-center` (`5/5`), `SigmaOS-cinnamon-screensaver` (`5/5`), `SigmaOS-cinnamon-settings-daemon` (`5/5`), `SigmaOS-cinnamon-themes` (`5/5`) | **35/35** across 7 crates | `[PASS] compliant` |
| `mintinstall` / `captain` | `SigmaOS-mintinstall` (includes local `.deb` / `.flatpakref` handler) | `5/5` | `[PASS] compliant` |
| `timeshift` | `SigmaOS-timeshift` | `1/1` | `[PASS] compliant` |
| `boot-repair` / `live-installer` | `SigmaOS-mx-tools`, `SigmaOS-debian-installer`, `SigmaOS-calamares`, `SigmaOS-live-installer` | `2/2` (`mx-tools`), `3/3` (`debian-installer`), `2/2` (`calamares`), `9/9` (`live-installer`) | `[PASS] compliant` |
| `linuxmint-keyring` / `mint-mirrors` / `mint-common` | `SigmaOS-pkgs-deb` (`trixie-sigmaos` + keyring builder), `SigmaOS-apt`, `SigmaOS-dpkg`, `SigmaOS-mint` | `29/29` (`apt`), `66/66` (`dpkg`), `6/6` (`mint`) | `[PASS] compliant` |
| `mintwelcome` / `blueman` / `policykit-1` / `drawing` / `xed` | `SigmaOS-welcome`, `SigmaOS-blueman`, `SigmaOS-polkit`, `SigmaOS-mint-drawing`, `SigmaOS-mint-editor`, `SigmaOS-mint-encryption-tool` | `smoke.sh` (`welcome`), `5/5` (`blueman`), `10/10` (`polkit`), `6/6` (`drawing`), `6/6` (`editor`), `4/4` (`encryption-tool`) | `[PASS] compliant` |

---

## 2. Remaining Mint 27 Capabilities & Next Targets for SigmaOS

- **Upgrade & System Admin Utilities:** `SigmaOS-mintupdate` (`15/15` tests) covers `mintupgrade` pinned-suite release transitions, `SigmaOS-mint` (`7/7` tests) includes `sysadm` boot-timeout/admin planning (`mintsysadm`), `SigmaOS-doctor` (`smoke.sh` passing; `[PASS] compliant`) covers crash/diagnostic reporting (`mintreport`), and `SigmaOS-mintinstall` (`5/5` tests) covers `captain` local `.deb`/`.flatpakref` handling.
- **Desktop Productivity & Media:** `warpinator` LAN peer-to-peer file transfer (`lan_transfer` module in `SigmaOS-network-setup`, `19/19` tests), `sticky` desktop notes (`notes` module in `SigmaOS-mint-editor`, `8/8` tests), `hypnotix` (M3U/PLS playlist parsing in `SigmaOS-media-player`), `bulky` (batch rename planner `plan_batch_rename` in `SigmaOS-file-manager-system`, `9/9` tests, `[PASS] compliant`), `xviewer`/`pix` (`probe` + `probe_directory` gallery indexer in `SigmaOS-image-viewer`, `13/13` tests), `xreader` (`SigmaOS-ilovepdf`, `10/10` tests, `[PASS] compliant`), `xed`/`nemo`/`thingy` (text/file-manager integration in `SigmaOS-desktop` (`10/10` tests) and `SigmaOS-file-manager-system`).
- **Artwork & Themes:** `mint-artwork`, `mint-themes`, `mint-l-theme`, `mint-x-icons`, `mint-y-icons`, `mint-cursor-themes`, `grub2-theme-mint`, `slick-greeter` — covered via `SigmaOS-bootloader-theme` (`5/5` tests, `[PASS] compliant`), `SigmaOS-waybar-themes` (`1/1` test), `SigmaOS-cinnamon-themes` (`5/5` tests), and `SigmaOS-desktop` (`10/10` tests) with strict SigmaOS branding.
