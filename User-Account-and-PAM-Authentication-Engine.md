# User Account and PAM Authentication Engine (`arch_omarchy_useradd_pam_v35.rs`)

## Overview
Automates the provisioning of desktop and service user accounts, group assignments, sudoers wheel privilege drop-ins, and Linux PAM authentication profiles according to Arch Linux security conventions and Omarchy desktop setups.

## Key Capabilities
- **Desktop Group Matrix**: Default assignment into `wheel`, `audio`, `video`, `input`, `storage`, `optical`, and `network`.
- **Useradd Command Synthesis**: Generates deterministic, flag-rich `useradd -m -s <shell> -G <groups> <username>` invocations.
- **Sudoers Rule Generation**: Generates `%wheel ALL=(ALL:ALL) ALL` or `%wheel ALL=(ALL:ALL) NOPASSWD: ALL` drop-ins.
- **PAM System-Auth Snippet**: Configures modern `pam_unix.so` with SHA-512 and `pam_limits.so` session rules.

## Verification
- Unit tested under `rustc --edition 2021 --test` with 4 AAA tests passing.
- Committed in `bf13b33bb5`.
