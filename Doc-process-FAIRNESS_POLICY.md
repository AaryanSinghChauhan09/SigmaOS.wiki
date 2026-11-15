# Scheduler Fairness Policy

## Policy
SigmaOS uses EEVDF (Earliest Eligible Virtual Deadline First) for CFS-compatible fairness.

## Rules
1. All runnable tasks receive CPU proportional to their weight (nice value).
2. No task starved beyond 100ms latency bound.
3. Interactive tasks boosted via dynamic nice adjustment.
4. Cgroup v2 `cpu.weight` controls group fairness.
5. BORE (Burst-Oriented Response Enhancer) patch optional for desktop workloads.
