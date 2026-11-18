# Rolling Release Update and Snapper Scheduler Engine (`arch_omarchy_update_scheduler_v35.rs`)

## Overview
SigmaOS incorporates a resilient rolling-release update scheduler inspired by Arch Linux's `checkupdates` and Omarchy's system maintenance tooling, paired with automated Snapper Btrfs pre- and post-update snapshot creation.

## Key Capabilities
- **Safe Upgrade Script**: Generates zero-risk upgrade workflows capturing pre-update Btrfs snapshots, invoking `yay -Syu` / `pacman -Syu`, and pairing post-update snapshots.
- **Systemd Timer and Service Generation**: Produces unit configurations for scheduled background checking.
- **AUR Integration**: Checks official repos and AUR packages concurrently via `checkupdates` and `yay -Qua`.

## Verification
- Unit tested under `rustc --edition 2021 --test` with 4 AAA tests passing.
- Committed in `bf13b33bb5`.
