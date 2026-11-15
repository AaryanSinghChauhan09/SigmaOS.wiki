# Context Switch Policy

## Policy
SigmaOS performs voluntary and preemptive context switches using the EEVDF scheduler.

## Rules
1. Context switch overhead MUST NOT exceed 10 us on x86_64.
2. FPU state saved lazily on first use after switch.
3. Arch-specific regsets saved in full on each switch.
4. `task_struct` cache-line aligned to 64 bytes.
5. Per-CPU run queues; no global lock on fast path.
