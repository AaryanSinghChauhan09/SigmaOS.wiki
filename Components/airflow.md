# SigmaOS-airflow

**Engine:** `data_engineering`  
**Category:** Data Engineering  
**Language:** rust

GitHub description is a placeholder; component scope remains unclassified.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-airflow

## API surface

- struct `DAGNode`
- struct `DAGEdge`
- struct `DAG`
- struct `ExecutionResult`
- struct `Executor`
- struct `ExecutorStatistics`
- struct `ManagerOptions`
- struct `ManagerStatistics`
- struct `WorkflowManager`
- struct `ManagerExport`
- struct `Options`
- struct `Schedule`
- struct `Scheduler`
- struct `SchedulerStatistics`
- struct `TaskDependency`
- struct `Task`
- struct `WorkflowRun`
- struct `TaskExecution`
- struct `Workflow`
- enum `NodeType`
- enum `ExecutionStatus`
- enum `Mode`
- enum `ScheduleType`
- enum `ScheduleStatus`
- enum `TaskType`
- enum `TaskStatus`
- enum `DependencyType`
- enum `WorkflowStatus`
- enum `WorkflowRunStatus`
- fn `activate()`
- fn `activate_schedule()`
- fn `activate_workflow()`
- fn `add_dependency()`
- fn `add_dependent()`
- fn `add_edge()`
- fn `add_log()`
- fn `add_node()`
- fn `add_run()`
- fn `add_tag()`
- fn `add_task()`
- fn `add_task_execution()`
- fn `add_task_to_workflow()`
- fn `archive()`
- fn `archive_workflow()`
- fn `can_run()`
- fn `cancel_execution()`
- fn `cancel_workflow_run()`
- fn `create_schedule()`
- fn `create_schedule_for_workflow()`
- fn `create_workflow()`
- fn `delete_execution()`
- fn `delete_schedule()`
- fn `delete_workflow()`
- fn `disable()`
