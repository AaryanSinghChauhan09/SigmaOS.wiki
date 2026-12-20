# SigmaOS-scheduler

**Engine:** `rust`  
**Category:** Scheduler  
**Language:** rust

CPU scheduling implementation for SigmaOS inspired by Linux kernel CFS and EEVDF

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-scheduler

## API surface

- enum `SchedulerPolicy`
- fn `priority()`
- fn `is_realtime()`
- fn `is_deadline()`
- fn `get_time_slice()`
- struct `RealtimeScheduler`
- fn `new()`
- fn `enqueue_task()`
- fn `dequeue_task()`
- fn `pick_next_task()`
- fn `task_tick()`
- fn `check_preempt_curr()`
- struct `DeadlineScheduler`
- fn `can_admit()`
- fn `utilization()`
- enum `TaskState`
- struct `Task`
- fn `update_stats()`
- struct `LoadBalancer`
- fn `balance()`
- fn `average_load()`
- fn `is_balanced()`
- enum `ScheduleFrequency`
- fn `parse()`
- fn `as_str()`
- enum `ScheduleStatus`
- struct `ScheduledTask`
- fn `set_status()`
- fn `set_enabled()`
- struct `SchedulerManager`
- fn `add_task()`
- fn `get_task()`
- fn `list_tasks()`
- fn `list_by_frequency()`
- fn `list_by_status()`
- fn `create_task()`
- fn `enable_task()`
- fn `disable_task()`
- fn `run_task()`
- fn `remove_task()`
