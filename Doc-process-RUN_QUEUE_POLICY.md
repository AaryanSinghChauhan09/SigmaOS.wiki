# Run Queue Policy

## Structure
Per-CPU run queues with 3 priority bands:
1. RT queue (SCHED_FIFO / SCHED_RR, priorities 0-99).
2. CFS red-black tree (SCHED_NORMAL / SCHED_BATCH).
3. Idle task (SCHED_IDLE).

## Rules
1. RT tasks always preempt CFS tasks.
2. CFS vruntime normalized across NUMA nodes.
3. Load balancing triggered every 4ms on SMP.
4. Run queue lock: per-CPU spinlock (no migration needed for single-CPU dequeue).
