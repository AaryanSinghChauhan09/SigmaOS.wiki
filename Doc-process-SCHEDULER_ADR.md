# Scheduler Architecture Decision Record

## ADR-001: Choose EEVDF over CFS

**Status**: Accepted

**Context**: Linux 6.6 introduced EEVDF as the default scheduler, replacing CFS lag-based selection.

**Decision**: SigmaOS adopts EEVDF with the BORE latency patch for desktop responsiveness.

**Consequences**:
- Improved interactive latency (avg -15% vs CFS in benchmarks).
- Requires kernel >= 6.6.
- BORE adds per-task burst tracking overhead (~5ns/switch).
