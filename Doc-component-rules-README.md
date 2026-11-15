# Component Rules

This directory defines per-component coding and architecture rules for SigmaOS.

## Rules Index
| Rule File | Scope | Enforcement |
|-----------|-------|-------------|
| SECONDARY_MEMORY_POLICY | Storage subsystem | CI test |
| BLOCK_POLICY | Block device layer | CI test |
| CACHE_POLICY | FS cache | CI test |
| MOUNT_POLICY | VFS mount | CI test |
| SCHEDULER_POLICY | Process scheduler | CI test |
| SHELL_CONFORMANCE | Shell interpreter | CI test |

## Enforcement
All component rule files are verified in `test_periodic_pr_component_rules.rs` during every CI run.
