# Processes and systemd

## Process inspection

```bash
ps -ef
ps aux --sort=-%mem | head -20
pstree -p <pid>
pgrep -af <pattern>
ls -l /proc/<pid>/exe /proc/<pid>/cwd
cat /proc/<pid>/cmdline | tr '\0' ' '; echo
cat /proc/<pid>/status | grep -E 'State|Threads|VmRSS|VmSwap'
ls -l /proc/<pid>/fd | head
lsof -p <pid> | head -40
```

Process states (STAT): `R` running, `S` interruptible sleep, `D` uninterruptible (usually I/O), `T` stopped, `Z` zombie. High thread counts and context switches can saturate CPU even when process count looks low.

## Signals

```bash
kill -TERM <pid>        # SIGTERM (15): graceful shutdown; default for most services
kill -HUP <pid>         # SIGHUP (1): reload config for many daemons
kill -INT <pid>         # SIGINT (2): Ctrl-C style
kill -KILL <pid>        # SIGKILL (9): immediate, no cleanup — last resort
pkill -TERM -f 'pattern'  # verify pattern matches only the intended processes first
```

- **SIGTERM first**; allow the app's shutdown timeout before considering SIGKILL.
- `kill -9` on databases/apps can leave locks, temp files, or partial writes; on PID 1 in a container it kills the container (and `docker stop`/`kubectl delete pod` is the right tool).
- If a process ignores SIGTERM, check why (handler bug, stuck D-state). A process in D-state cannot be killed until the I/O completes.
- Verify with `ps -p <pid>` after signaling; confirm the replacement service is healthy after restart.

## Zombies and stuck processes

```bash
ps -eo pid,ppid,stat,comm | awk '$3 ~ /Z/'
ps -eo pid,stat,wchan:32,comm | awk '$2 ~ /D/'
```

- Zombies are already dead; they occupy a PID until the **parent** reaps them. You can't kill a zombie — fix/restart the parent or investigate why it isn't waiting on children.
- D-state processes are blocked in the kernel (disk, NFS, network filesystem). Killing won't help; resolve the underlying I/O.

## systemd services

```bash
systemctl status <unit>
systemctl --failed --no-pager
systemctl cat <unit>
systemctl show <unit> -p ExecMainStatus,Result,ActiveState,SubState
journalctl -u <unit> -n 200 --no-pager
journalctl -u <unit> -f
journalctl -u <unit> --since "30 minutes ago" -p err
systemctl restart <unit>
systemctl reload <unit>
systemctl daemon-reload          # after editing unit files
systemctl edit <unit>            # drop-in override
```

- After editing a unit file: `systemctl daemon-reload` then restart; a failed start reports the exit code in `systemctl status`/`journalctl`.
- `ExecStart` path/executable missing, permission denied, wrong working directory, environment variables absent in the unit, or port already in use are common causes. Test the command manually as the unit's user (`sudo -u <user> ...`).
- `systemctl list-dependencies <unit>` shows ordering; `systemd-analyze blame`/`critical-chain` for slow boot.
- Timers: `systemctl list-timers --all`, `journalctl -u <timer>.service`.

## Resource limits

```bash
ulimit -a
prlimit --pid <pid>
cat /proc/<pid>/limits
systemctl show <unit> -p LimitNOFILE
grep -r . /etc/security/limits.d/ 2>/dev/null
```

- "Too many open files" (`EMFILE`): raise `LimitNOFILE` in the unit or limits.conf, then restart; check for fd leaks (`ls /proc/<pid>/fd | wc -l`, `lsof -p`).
- Systemd units don't read `/etc/security/limits.conf` the same way — set `LimitNOFILE=` in the unit/drop-in.

## Deep inspection

```bash
strace -f -p <pid> -e trace=file -tt -T       # file syscalls, short run
strace -f -p <pid> -c                          # syscall summary (attach briefly)
strace -f -c ./command                         # for a reproducible failing command
lsof -p <pid>
cat /proc/<pid>/stack                          # kernel stack (root, may be restricted)
pidstat -w 1 5                                 # context switches
perf top -p <pid>                              # if perf is available
```

- `strace` slows the process significantly; keep it short, target one PID, and avoid running it on high-throughput production services during peak.
- For app-level issues, check the app's own logs/metrics before syscall tracing.

## Scheduling and limits

- `nice`/`renice` adjust CPU priority; `ionice` adjusts I/O priority; `taskset -c` pins CPU affinity; `chrt` for real-time scheduling (rarely appropriate on shared hosts).
- Cgroups v2 (`systemd-cgls`, `systemd-cgtop`) show resource usage by service/slice; check `cpu.max`/`memory.max` under `/sys/fs/cgroup`.

## Cron and containers

```bash
crontab -l
ls -la /etc/cron.d /etc/cron.hourly
journalctl -u cron --since "1 hour ago"
docker ps; docker logs --tail=100 <container>
docker inspect <container> --format '{{.State.ExitCode}} {{.State.OOMKilled}}'
kubectl logs <pod> --previous
```

- Cron jobs often cause periodic CPU/disk/network spikes; check the schedule against incident times.
- Containers: PID 1 should handle signals and reap zombies; `docker exec`/`kubectl exec` sees the container's namespaces, not host processes. Use `nsenter` from the host with care.
- Exit 137 = SIGKILL/OOM; exit 143 = SIGTERM; exit 1 = generic app failure; exit 127 = command not found.
