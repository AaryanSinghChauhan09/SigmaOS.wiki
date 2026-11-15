# CPU Affinity Policy

## Rules
1. Real-time tasks pinned to isolated CPUs (`nohz_full`).
2. Interrupt affinity follows `irqbalance` defaults unless overridden.
3. NUMA-aware allocation: tasks prefer local NUMA node memory.
4. `taskset` or `numactl` required for pinning; sched_setaffinity(2) in Rust via libc crate.
5. Affinity changes logged to `sigmamon` audit ring.
