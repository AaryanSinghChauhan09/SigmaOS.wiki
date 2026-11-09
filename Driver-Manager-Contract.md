# SigmaOS driver manager contract

`SigmaOS-driver-manager` provides deterministic, in-memory registration and
exact PCI vendor/device matching. It does not load kernel modules or access
hardware; those operations belong to a privileged driver backend.

- `register_driver()` rejects blank names, repeated names, and ambiguous
  vendor/device matches with `DriverManagerError`.
- `match_and_attach()` marks the unique matching registration active.
- `status()` provides a read-only lifecycle query.
- `detach()` returns an active driver to the loaded state and reports unknown
  names explicitly.

The system integration layer owns device discovery, authorization, and actual
driver loading. This keeps the registry testable without hardware and avoids
implying a successful device operation when only policy state changed.

See [SigmaOS-driver-manager](https://github.com/AaryanSinghChauhan09/SigmaOS-driver-manager)
and its [component registry entry](Component-SigmaOS-driver-manager.md).
