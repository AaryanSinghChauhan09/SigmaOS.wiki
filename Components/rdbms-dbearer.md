# SigmaOS-rdbms-dbearer

**Engine:** `database`  
**Category:** Databases  
**Language:** rust

> DBearer — DB Client — Relational database / data platform integration for SigmaOS. Part of the SigmaOS ecosystem.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-rdbms-dbearer

## API surface

- enum `DbEngine`
- struct `QueryResult`
- struct `Transaction`
- enum `DbError`
- struct `DbearerConnection`
- fn `new()`
- fn `connect()`
- fn `disconnect()`
- fn `execute_query()`
- struct `ConnectionPool`
- fn `add_connection()`
- fn `get_connection()`
- fn `connection_count()`
