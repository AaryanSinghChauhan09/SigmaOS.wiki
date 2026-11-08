# SigmaOS Arch Update Manager

`SigmaOS-arch-update` checks installed package versions against the local
pacman sync databases and can run a complete system upgrade after an explicit
confirmation.

## Architecture

- `parse_upgrade_list` is a pure parser for pacman's `name old -> new` output.
- `PacmanUpdateManager` owns update policy and calls an injected
  `CommandRunner`; production execution uses direct process arguments and never
  invokes a shell.
- `SystemCommandRunner` captures read-only queries and inherits the terminal
  for the interactive upgrade, so pacman can display prompts and progress.
- The CLI defaults to a read-only `pacman -Qu` check. `--apply` requires the
  user to type `yes` before it runs `pacman -Syu`.

## Usage

```sh
arch-update --check
arch-update --apply
```

`--check` uses existing local sync databases and does not refresh repositories.
The update command uses pacman's normal privilege checks and interactive
confirmation. The manager does not wrap commands in `sudo` or bypass policy.

## Validation

The component tests cover version parsing, malformed output, the exact
read-only query arguments, and the interactive full-upgrade invocation using
an injected fake runner. Run them with `cargo test` in the component checkout.

Source: [SigmaOS-arch-update](https://github.com/AaryanSinghChauhan09/SigmaOS-arch-update).
