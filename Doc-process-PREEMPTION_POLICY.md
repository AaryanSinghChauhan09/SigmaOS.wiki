# Preemption Policy

## Kernel Preemption Model
SigmaOS uses `PREEMPT_DYNAMIC` allowing runtime selection between:
- `none`: server workloads (throughput)
- `voluntary`: balanced
- `full`: desktop/interactive (default)

## Rules
1. Preemption MUST be disabled in spinlock critical sections.
2. `might_sleep()` annotation required in preemptible context.
3. RCU read-side critical sections non-preemptible unless PREEMPT_RCU.
4. IRQ handlers always non-preemptible.
