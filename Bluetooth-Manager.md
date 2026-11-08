# SigmaOS Bluetooth Manager

`SigmaOS-blueman` provides adapter status, known-device listing, pairing,
connection, and disconnection through BlueZ's `bluetoothctl` command.

## Architecture

- `BluetoothManager` owns adapter and device operations and accepts an
  injectable `CommandRunner`.
- `SystemCommandRunner` invokes BlueZ directly with argument vectors; it never
  uses a shell. Read-only commands capture output, while pair/connect actions
  inherit the terminal for authorization or agent prompts.
- Pure parsers handle adapter state and device listings. Device addresses are
  validated before any process is started.
- The CLI remains a thin interface over the library API.

## Usage

```sh
sigmaos-blueman status
sigmaos-blueman devices
sigmaos-blueman pair AA:BB:CC:DD:EE:FF
sigmaos-blueman connect AA:BB:CC:DD:EE:FF
sigmaos-blueman disconnect AA:BB:CC:DD:EE:FF
```

The component requires BlueZ and `bluetoothctl` on `PATH`. It delegates
authorization to BlueZ and the system's configured policy; it does not bypass
daemon permissions or invoke a shell.

## Validation

`cargo test` covers adapter parsing, names containing spaces, malformed device
addresses, direct BlueZ arguments, and the existing component construction API.

Source: [SigmaOS-blueman](https://github.com/AaryanSinghChauhan09/SigmaOS-blueman).
