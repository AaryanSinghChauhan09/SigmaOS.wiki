# SigmaOS-airflow

**Engine:** `data_engineering`  
**Category:** Data Engineering  
**Language:** rust

SigmaOS-airflow — minimal DAG runner for SigmaOS.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-airflow

## API surface

- enum `AirflowError`
- enum `RunStatus`
- struct `DagState`
- fn `valid_dag_name()`
- fn `dags_dir()`
- fn `state_dir()`
- fn `list_dags()`
- fn `dag_state()`
- fn `run_dag()`
- struct `Component`
- fn `new()`
- fn `init()`
- fn `is_ready()`
- fn `run()`
- fn `reset()`
- enum `ComponentError`
