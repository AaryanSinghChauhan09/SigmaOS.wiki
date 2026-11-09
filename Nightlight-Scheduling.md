# SigmaOS nightlight scheduling

The nightlight component exposes its scheduling API from the Rust crate's
`nightlight` module. Callers supply local wall-clock time explicitly, so the
component stays independent of platform clocks and timezone libraries.

## Schedule behavior

- `NightlightSchedule::validate()` rejects hours outside `0..24`, minutes
  outside `0..60`, and temperatures outside `1000..=10000 K`.
- `is_active_at(hour, minute)` evaluates a half-open interval: the start is
  active and the end is inactive.
- A range crossing midnight, such as `20:00–07:00`, is active from 20:00
  through 06:59.
- Equal start and end times mean all day when the schedule is enabled.
- `NightlightManager::apply_schedule_at(hour, minute)` applies the configured
  temperature while active and returns to daylight temperature outside the
  schedule. Invalid schedule data or input time returns an error.

The embedding session manager owns local-time and timezone policy and should
pass the corresponding wall-clock time when evaluating the schedule.

See [SigmaOS-nightlight](https://github.com/AaryanSinghChauhan09/SigmaOS-nightlight)
and its [component registry entry](Component-SigmaOS-nightlight.md).
