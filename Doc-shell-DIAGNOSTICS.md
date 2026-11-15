# Shell Diagnostics

## Error Reporting
`sigmash` reports errors to stderr with format:
`sigmash: <command>: <error message>`

## Debug Mode
`sigmash -x` enables xtrace; each command printed before execution with `+ ` prefix.

## Exit Code Propagation
Pipeline exit code = last command exit code (POSIX Section 2.9.2).
`set -o pipefail` changes this to first non-zero.
