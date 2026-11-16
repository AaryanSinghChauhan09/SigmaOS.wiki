# SigmaOS-rdbms-duckdb

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS DuckDB in-process analytics RDBMS component - Rust implementation with AAA tests

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-rdbms-duckdb

## API surface

- struct `Column`
- struct `Table`
- struct `DuckDb`
- struct `AnalyticsQuery`
- enum `ColumnType`
- fn `create_table()`
- fn `create_table_sql()`
- fn `ddl()`
- fn `drop_table()`
- fn `filter()`
- fn `has_table()`
- fn `new()`
- fn `select_col()`
- fn `table_count()`
- fn `to_sql()`
- fn `with_limit()`
