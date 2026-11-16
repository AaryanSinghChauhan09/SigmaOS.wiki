# SigmaOS-scheduler

**Engine:** `rust`  
**Category:** Scheduler  
**Language:** rust

CPU scheduling implementation for SigmaOS inspired by Linux kernel CFS and EEVDF

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-scheduler

## API surface

- struct `CpuSet`
- struct `CpuSetIter`
- struct `CfsScheduler`
- struct `DeadlineScheduler`
- struct `EevdfScheduler`
- struct `LoadBalancer`
- struct `RealtimeScheduler`
- struct `RunQueue`
- struct `LoadInfo`
- struct `Scheduler`
- struct `CpuAffinityMask`
- struct `NumaDomainTopology`
- struct `ProcessCpuAssigner`
- struct `BoreTask`
- struct `BoreRunQueue`
- struct `BoreSchedulerEngine`
- struct `SchedulerProcessControlBlock`
- struct `SchedulerCore`
- struct `CState`
- struct `CpuIdleGovernor`
- enum `SchedulerPolicy`
- enum `BoreTaskState`
- enum `TaskType`
- enum `ProcessState`
- enum `SchedulerError`
- enum `SchedulingPolicy`
- enum `BpfMapType`
- enum `SchedError`
- enum `ComputeUnit`
- enum `TaskState`
- enum `ServiceState`
- enum `CpuFrequency`
- enum `ThermalState`
- enum `ProcessPriority`
- enum `RunQueueError`
- enum `SchedExtOp`
- enum `Priority`
- enum `TaskWorkloadType`
- enum `FreqGovernorMode`
- enum `ThreadState`
- trait `Process`
- trait `ProcessScheduler`
- trait `Schedulable`
- trait `Scheduler`
- trait `Thread`
- trait `MCSScheduler`
- trait `RealTimeScheduler`
- fn `activate()`
- fn `add_batch()`
- fn `add_compute_unit()`
- fn `add_fifo()`
- fn `add_idle()`
- fn `add_rr()`
- fn `add_service()`
- fn `add_task()`
- fn `add_task_for_user()`
- fn `admit_task()`
- fn `advance_time()`
- fn `all()`
- fn `all_cores()`
- fn `as_mhz()`
- fn `assign_compute_unit()`
- fn `assign_process_affinity()`
- fn `available_policies()`
- fn `average_load()`
- fn `balance()`
- fn `balance_load()`
- fn `boost_priority()`
- fn `boost_starved_tasks()`
- fn `bore_advance_clock()`
- fn `bore_nice_to_weight()`
- fn `bore_penalty()`
