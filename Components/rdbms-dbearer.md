# SigmaOS-rdbms-dbearer

**Engine:** `database`  
**Category:** Databases  
**Language:** rust

No GitHub description is set; component scope remains unclassified.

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
