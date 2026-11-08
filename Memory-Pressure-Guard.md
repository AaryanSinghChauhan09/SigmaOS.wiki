# Memory Pressure Guard

SigmaOS's `system::oom_guard` component translates Linux Pressure Stall
Information (PSI) into advisory memory pressure recommendations. It is a
policy input for the system service layer, not a process killer.

## Current behavior

- Parses `some` and `full` `avg10` fields from `/proc/pressure/memory`.
- Rejects missing or malformed `some` data and averages outside 0–100%.
- Uses configurable thresholds to recommend normal operation, a notification,
  memory reclaim, or preparation for configured process eviction.
- Does not send signals or write cgroup controls. The caller retains those
  decisions and must provide its own protection and authorization policy.

The default policy notifies at 5% `some` pressure, requests reclaim at 10%,
and recommends preparing eviction at 2% `full` pressure. These are starting
defaults, not claims of a tuned production policy. PSI's `avg10` is the
resource stall share averaged over ten seconds.

## Design references

- [systemd resource pressure handling](https://systemd.io/PRESSURE/) describes
  PSI-based pressure handling and cgroup-aware responses.
- [systemd-oomd](https://github.com/systemd/systemd/tree/main/src/oom) informs
  the use of PSI and cgroup context for pressure decisions.
- [earlyoom](https://github.com/rfjakob/earlyoom) demonstrates a low-overhead
  userspace response to memory and swap exhaustion. SigmaOS currently keeps
  the response advisory and leaves process selection and signaling to a later,
  explicitly authorized service integration.

## Integration work

The next integration step is to collect PSI and cgroup v2 memory events in the
system service, add protected-process and per-workload policy, and expose the
recommendation through diagnostics. Any process termination path must remain
explicit, auditable, and separately configured.
