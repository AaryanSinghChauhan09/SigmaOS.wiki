# SigmaOS-tools-airbyte

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS Tools Airbyte - ELT data pipeline connector engine

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-tools-airbyte

## API surface

- enum `CsvError`
- fn `parse_csv()`
- fn `records_to_jsonl()`
- fn `parse_jsonl()`
- fn `parse_json_array()`
- enum `FieldType`
- struct `SchemaField`
- struct `AirbyteConnector`
- struct `Record`
- struct `SyncReport`
- fn `new()`
- fn `extract()`
- fn `transform()`
- fn `load()`
- fn `sync()`
