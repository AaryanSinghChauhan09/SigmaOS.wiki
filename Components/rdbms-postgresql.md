# SigmaOS-rdbms-postgresql

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS PostgreSQL RDBMS component - Rust implementation with AAA tests

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-rdbms-postgresql

## API surface

- struct `Component`
- struct `PgVersion`
- struct `PgConnectionString`
- struct `PgUser`
- struct `PgTable`
- enum `PgRole`
- fn `create_sql()`
- fn `has_role()`
- fn `is_compatible()`
- fn `new()`
- fn `qualified_name()`
- fn `select_all_sql()`
- fn `to_libpq_dsn()`
- fn `to_uri()`
- fn `with_role()`
