# Scheduler Policy

## Default Configuration
- Algorithm: EEVDF + BORE patch
- Tick rate: 250 Hz (CONFIG_HZ_250)
- Preemption: PREEMPT_DYNAMIC (default: full for desktop)
- CFS bandwidth: enabled, 100ms period

## Priority Hierarchy
1. SCHED_DEADLINE (EDF, kernel threads)
2. SCHED_FIFO (RT)
3. SCHED_RR (RT round-robin)
4. SCHED_NORMAL (CFS/EEVDF)
5. SCHED_BATCH
6. SCHED_IDLE
