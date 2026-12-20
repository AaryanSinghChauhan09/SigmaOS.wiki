# SigmaOS-rdbms-duckdb

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS DuckDB in-process analytics RDBMS component - Rust implementation with AAA tests

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-rdbms-duckdb

## API surface

- enum `ColumnType`
- struct `Column`
- fn `new()`
- fn `ddl()`
- struct `Table`
- fn `create_table_sql()`
- struct `DuckDb`
- fn `create_table()`
- fn `has_table()`
- fn `drop_table()`
- fn `table_count()`
- struct `AnalyticsQuery`
- fn `select_col()`
- fn `filter()`
- fn `with_limit()`
- fn `to_sql()`
