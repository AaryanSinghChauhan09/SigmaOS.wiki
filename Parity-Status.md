# SigmaOS Parity Status

Tracking progress toward Arch Linux / Linux Mint / Omarchy parity.

## Component coverage

- **12,300+** `SigmaOS-*` repositories — one repo per component
- **12 code archetypes** in `generate_sigmaos_components.py`:
  - Arch-inspired: `pkgbuild`, `unit`, `rule`
  - Omarchy-inspired: `desktop`, `ini`
  - General: `tool`, `registry`, `service`, `plugin`, `parser`, `asset`, `plan`
- All generated crates: `#![forbid(unsafe_code)]`, fail-fast errors,
  deterministic `cargo test` suites, single `main` branch, no `.md`/`.txt`
  on `main` (docs live here in the wiki)

## Consolidation

- 59 redundant separator/case-duplicate directories archived to
  `attic/consolidated-2026-11-08/`; canonical lowercase-dash names kept
- 0 stub crates, 0 archetype mismatches

## Recently added for parity

- Arch system: `udev-rules`, `hwdb`, `modules-load`, `smbios`, `dmi`,
  `block`, `char`, `dhcp-client`, `nat`
- Omarchy stack: `hyprlock`, `hypridle`, `hyprpicker`, `swaybg`, `wlogout`,
  `swaylock-effects`, `tofi`, `swaync`, `ghostty`, `noctalia`, `ironbar`,
  `cava`, `yazi`, `zoxide`, `eza`, `jq`, `blueman`, `avahi`, `omarchy*`
- Arch base tools: `alsa-utils`, `asp-rs`, `bolt`, `elfutils`, `fuse2/3`,
  `gamemode`, `hunspell`, `iputils`, `krb5`, `nss`, `nss`, `pinentry`,
  `sbsigntools`, `syslinux`, `usbutils`, `xkeyboard-config`, and more

## GitHub sync

Local commits are complete; remote pushes are throttled by GitHub's
repository-creation rate limit. `push_retry.py` creates missing repos
with backoff; `sync_all_existing_remotes.py` pushes existing remotes.
