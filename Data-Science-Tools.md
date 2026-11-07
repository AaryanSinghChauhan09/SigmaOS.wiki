# Data Science Tools Architecture & Strategy

> Authoritative architectural specification for the SigmaOS Data Science and Tabular Analytics Suite.
> Follows all core engineering principles: Cache-Conscious Design, Zero-Copy Streams, AAA Testing, Component Isolation, and Clean Abstraction.

---

## 1. Executive Overview

SigmaOS provides a native, high-performance data science and analytics environment. Rather than relying on heavyweight legacy runtimes, SigmaOS structures tabular computing, office data interchange, and enterprise connectors into isolated, lightweight, modular Rust components following single responsibility and pristine source discipline.

```mermaid
flowchart TD
    subgraph Storage["Raw Data & Files"]
        XLSX["XLSX / XLSB Workbooks"]
        CSV["Parquet / CSV / Arrow"]
        MSXML["OpenXML / MS Fabric Datasets"]
    end

    subgraph Adapters["Interoperability Layer"]
        Excel["SigmaOS-data-science-tools-ms-excel"]
        MS["SigmaOS-data-science-tools-ms"]
    end

    subgraph Compute["Core Analytics Engine"]
        Engine["SigmaOS-data-science-engine"]
        Core["SigmaOS-data-science"]
    end

    XLSX --> Excel
    MSXML --> MS
    CSV --> Core
    Excel --> Engine
    MS --> Engine
    Engine --> Core
```

---

## 2. Component Directory

### `SigmaOS-data-science-tools-ms-excel`
- **Functional Contract**: OpenXML/XLSX binary and XML stream parser, formula evaluation tree, in-memory cell coordinate matrix, and zero-copy tabular ingestion.
- **Principles Applied**:
  - *Cache Conscious Design*: Cell coordinates and sparse matrices mapped for continuous L1/L2 cache locality.
  - *Arrange-Act-Assert (AAA)*: Strict deterministic unit tests validating coordinate translation, formula resolution, and multi-sheet workbooks.
  - *Zero-Copy*: Slicing byte streams directly from memory-mapped files without heap allocations during bulk import.
- **Provides**: `xlsx-io`, `formula-evaluator`, `tabular-data-stream`, `ms-excel-interop`.

### `SigmaOS-data-science-tools-ms`
- **Functional Contract**: Enterprise Microsoft analytics ecosystem connectors, OpenXML format adapters, Azure ML runtime bridge, and PowerBI tabular dataset synchronization.
- **Principles Applied**:
  - *Interface Segregation*: Separate narrow traits for cloud authentication, dataset cataloging, and streaming telemetry.
  - *Law of Demeter*: Consumers only interact with immediate gateway abstractions, hiding underlying network protocols.
  - *Defensive Programming*: Strict verification of URI schemas, payload checksums, and token rotation.
- **Provides**: `openxml-connectors`, `azure-ml-bridge`, `powerbi-tabular-model`.

### `SigmaOS-data-science`
- **Functional Contract**: High-level statistical routines, exploratory data analysis workflows, matrix abstractions, and dataframe manipulations.
- **Provides**: `dataframe`, `statistics`, `eda-pipeline`.

### `SigmaOS-data-science-engine`
- **Functional Contract**: Low-level vectorized execution engine, SIMD acceleration (AVX-512, NEON), parallel query dispatch, and memory-mapped columnar cache.
- **Provides**: `simd-compute`, `columnar-cache`, `query-dispatcher`.

---

## 3. Testing and Verification Evidence

Both MS Excel and MS integration components implement complete deterministic test suites following the **Arrange-Act-Assert (AAA)** discipline:

1. **Cell Assignment and Coordinate Retrieval**: Validates cell insertion, retrieval, and sparse allocation across arbitrary coordinates.
2. **Multi-Sheet Workbook Management**: Tests cross-sheet referencing, sheet enumeration, and lifecycle supervision.
3. **Enterprise Gateway Lifecycle**: Tests connection state transitions, authentication validations, and dataset registration.

---

## 4. Engineering Principles Compliance

- **Single Repository per Component**: Dedicated repositories decouple tabular interchange from core OS syscalls.
- **Clean Main Branch**: Repositories contain pure Rust source code, build manifests (`Cargo.toml`), component contracts (`COMPONENT.toml`), and license files; all documentation is centralized within this GitHub Wiki.
- **Single Main Branch**: No redundant branch sprawl; only `main` is maintained and synchronized.
