# SigmaOS power manager policy

`SigmaOS-power-manager` now exposes deterministic, mechanism-neutral policy
decisions for lid close and idle timeout. The library does not suspend the
machine or control display hardware itself; the session manager or a privileged
backend owns those operations.

- `action_on_lid_close()` maps the configured lid action to a power action, or
  `None` for `DoNothing`.
- `action_after_idle_minutes(elapsed)` returns `Suspend` after the configured
  threshold. A threshold of zero disables idle suspension.
- Decisions are pure queries and do not mutate configuration or perform I/O.

This keeps policy separate from mechanism and lets integrations enforce their
own permissions, inhibitor locks, and user confirmation rules.

See [SigmaOS-power-manager](https://github.com/AaryanSinghChauhan09/SigmaOS-power-manager)
and its [component registry entry](Component-SigmaOS-power-manager.md).
