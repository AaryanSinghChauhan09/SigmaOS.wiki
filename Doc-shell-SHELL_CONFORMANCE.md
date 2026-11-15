# Shell Conformance

## POSIX.1-2017 Conformance Target
`sigmash` targets full POSIX.1-2017 Section 2 (Shell Command Language) conformance.

## Test Suite
Conformance verified via:
1. `run_sigma_tests.sh` -> shell grammar tests
2. Austin Group test suite (subset)
3. `test_shell_conformance_aaa` in `tests/test_omarchy_parity.py`

## Known Deviations
- `echo` behavior: SigmaOS `echo` does NOT interpret `-n` as a literal string (follows GNU behavior, not POSIX).
- `local` keyword: supported as extension (not POSIX).
