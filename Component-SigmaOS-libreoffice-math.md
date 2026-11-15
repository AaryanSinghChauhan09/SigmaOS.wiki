# SigmaOS LibreOffice Math

> **Mathematical Equation Syntax Parser & Symbolic Expression Evaluator**  
> *Sovereign SigmaOS Operating System Architecture Specification*

---

## 1. Overview
The `SigmaOS LibreOffice Math` component provides a dedicated, highly cohesive, loosely coupled subsystem designed according to Gall's Law, Arrange-Act-Assert discipline, and zero-stub engineering principles.

Expression tree evaluation (Add, Sub, Mul, Div, Pow, Variable substitution) and LaTeX mathematical string rendering.

---

## 2. Architecture & Design Principles
- **No Stubs, Actual Working Code**: Complete Rust implementation with verified zero warnings under `-D warnings`.
- **Arrange-Act-Assert (AAA)**: Comprehensive unit and integration test coverage with `_aaa` naming convention.
- **Fail-Fast & Defensive Programming**: Strict boundary validation, overflow protection, and robust error propagation.
- **Single Branch per Repository**: Main branch tracking rolling releases.
- **Modularity & Information Hiding**: Encapsulated state machines with clean public interfaces.

---

## 3. Key Data Structures & API Reference
Refer to the component's `src/lib.rs` and `tests/integration_test.rs` in the repository for detailed function signatures and test vectors.

---

## 4. Testing & Verification
Verified with:
```bash
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --verbose
```
All tests follow the AAA test structure and assert deterministic state transitions.
