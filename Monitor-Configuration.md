# SigmaOS monitor configuration

`SigmaOS-monitor` exposes a reusable display-monitor model from its crate's
`monitor` module. It validates display configuration before callers hand it to
a compositor or hardware backend.

- `MonitorConfig::validate()` checks resolution (up to 7680×4320), refresh
  rate (24–360 Hz), and a nonzero integer scale factor.
- `Monitor::try_with_config()` rejects invalid initial settings with a typed
  `MonitorConfigError`.
- Existing setter methods validate resolution and refresh changes; brightness
  is clamped to 0–100.
- `Monitor::with_config()` remains available for compatibility. Call
  `validate()` on its config before applying it to a backend.

The crate models configuration and power state. The compositor or driver layer
owns direct device control and should treat validation as a precondition, not
as proof that a monitor supports a requested mode.

See [SigmaOS-monitor](https://github.com/AaryanSinghChauhan09/SigmaOS-monitor)
and its [component registry entry](Component-SigmaOS-monitor.md).
