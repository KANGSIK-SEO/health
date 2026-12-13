# health — System Failure Analysis Mission (Linux & OS)

> **Finding and fixing the cause when a computer suddenly slows down or hangs**
> A deliverable produced by running `agent-leak-app` (a Python-based Linux binary) in a production-like
> environment, inferring the three major system failures (**Memory Leak/OOM · CPU Spike · Deadlock**)
> from monitoring data and logs, and recording the results as GitHub Issue-style technical reports.

## 📋 Submitted Reports (3)
| # | Failure | Report | One-line conclusion |
|---|------|--------|-----------|
| 1 | **OOM Crash** | [reports/01_OOM.md](reports/01_OOM.md) | Memory leak → MemoryGuard self-termination |
| 2 | **CPU Latency** | [reports/02_CPU.md](reports/02_CPU.md) | CPU load exceeded the safe threshold → terminated to prevent over-occupation |
| 3 | **Deadlock** | [reports/03_Deadlock.md](reports/03_Deadlock.md) | Two threads in a circular wait → unresponsive (PID still alive) |

(Optional) Bonus: [reports/04_Scheduling.md](reports/04_Scheduling.md) — Inferring the scheduling algorithm

## 🖥️ Execution Environment
- OS: Ubuntu 24.04.5 LTS (x86_64), run in isolation inside a Lima VM (Apple Virtualization) on macOS
- Execution account: `kangsikseoul0852` (uid 1267600599, **not root**)
- Binary: `agent-leak-app-x86`
- Monitoring: [`monitor.sh`](monitor.sh), `ps`, `top`, `pstree`, `ps -L`, `/proc/<tid>/wchan`

## ⚙️ Boot Conditions (all must be met to start)
| Item | Setting |
|------|------|
| Execution account | non-root |
| AGENT_HOME | `~/agent` |
| AGENT_PORT | 15034 (fixed) |
| AGENT_UPLOAD_DIR | `$AGENT_HOME/upload_files` (must exist) |
| AGENT_KEY_PATH | `$AGENT_HOME/api_keys` (must exist) |
| AGENT_LOG_DIR | `$AGENT_HOME/logs` (must be writable) |
| secret.key | `$AGENT_HOME/api_keys/secret.key` = `agent_api_key_test` |
| Network | bound to `0.0.0.0:15034` |

## 🔁 How to Reproduce
```bash
cd "$AGENT_HOME"
source ~/.agent_env

# 1) OOM — shorten the memory fuse
export MEMORY_LIMIT=50  CPU_MAX_OCCUPY=100 MULTI_THREAD_ENABLE=false
./agent-leak-app

# 2) CPU — push the load ceiling above the safe line (50%)
export MEMORY_LIMIT=512 CPU_MAX_OCCUPY=95  MULTI_THREAD_ENABLE=false
./agent-leak-app

# 3) Deadlock — multithreading ON (unresponsive → Ctrl+C)
export MEMORY_LIMIT=512 CPU_MAX_OCCUPY=10  MULTI_THREAD_ENABLE=true
./agent-leak-app
```

## 🎛️ Failure Control Variables at a Glance
| Failure | Variable | Before (failure) | After (survives) |
|------|------|-------------|-------------|
| OOM | `MEMORY_LIMIT` | 50 | 512 |
| CPU | `CPU_MAX_OCCUPY` | 95 | 10 |
| Deadlock | `MULTI_THREAD_ENABLE` | true | false |

## 📂 Evidence
`evidence/` folder — actual execution logs, monitoring figures, and system tool output for each case.
```
evidence/
  oom_before_app.log / oom_before_monitor.log / oom_after_app.log
  cpu_before_app.log / cpu_before_monitor.log / cpu_after_app.log
  deadlock_app.log   / deadlock_diagnosis.log / deadlock_after_app.log
```

## 🎯 Summary of Learning Objectives Achieved
- Demonstrated with logs and figures how a memory leak linearly grows the heap until self-termination
- Explained the principle by which a process's CPU over-occupation exceeds the safe threshold and is terminated for protection
- Diagnosed a deadlock with system tools as "PID alive + CPU 0% + logs stalled + futex wait"
- Wrote all 3 cases up as GitHub Issue reports following the 5W1H method
