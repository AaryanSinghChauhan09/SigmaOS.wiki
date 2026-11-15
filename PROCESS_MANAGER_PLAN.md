# Process Manager Plan

## Components
| Component | Role |
|-----------|------|
| `kernel/fork.c` | `fork()` / `clone()` implementation |
| `kernel/exec.c` | `execve()` with ELF loader |
| `kernel/exit.c` | Process cleanup and zombie reaping |
| `kernel/signal.c` | Signal delivery and masking |
| `fs/proc/` | `/proc/<pid>/` procfs entries |

## Process Lifecycle
```
fork() -> TASK_RUNNING -> [blocked/sleeping] -> TASK_INTERRUPTIBLE
                                            -> TASK_UNINTERRUPTIBLE
                                            -> exit() -> TASK_ZOMBIE -> wait() -> freed
```

## Namespace Support
SigmaOS supports all Linux namespaces for container isolation:
pid, net, mnt, uts, ipc, user, cgroup, time.
