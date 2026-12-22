# CPU and Memory

## Load average and CPU

```bash
uptime                      # load 1/5/15 min; compare with nproc
nproc
cat /proc/loadavg           # runnable/total, last PID
top -o %CPU                 # or htop
vmstat 1 5                  # r=run queue, b=blocked, us/sy/id/wa/st, si/so swap
mpstat -P ALL 1 5           # per-CPU breakdown (sysstat package)
pidstat -u 1 5              # per-process CPU (sysstat)
ps -eo pid,ppid,user,stat,%cpu,%mem,rss,comm --sort=-%cpu | head -20
top -H -p <pid>             # threads of a process
```

Reading `top` CPU modes:

- **us** user space, **sy** kernel, **ni** niced, **id** idle, **wa** I/O wait, **hi/si** interrupts/softirqs, **st** steal (hypervisor contention on VMs/cloud).
- High **wa** means CPU is waiting on disk/network I/O — investigate I/O, not CPU.
- High **st** on a VM means the host is overcommitted; consider a different instance size/host.
- Load average on Linux counts runnable **and** uninterruptible (D-state) tasks. Load > `nproc` with low CPU usage often means I/O or memory pressure.
- D-state processes: `ps -eo pid,stat,wchan:32,comm | awk '$2 ~ /D/'` — often blocked on disk/NFS/network filesystems.

## Memory

```bash
free -h                     # focus on "available", not "free"
cat /proc/meminfo | head -20
vmstat 1 5                  # si/so (swap in/out) > 0 ongoing = memory pressure
ps -eo pid,user,rss,vsz,pmem,comm --sort=-rss | head -20
smem -tk                    # PSS/USS view if installed
cat /proc/<pid>/smaps_rollup  # Pss/Rss of one process
cat /proc/<pid>/status | grep -E 'VmRSS|VmSwap|Threads'
```

- `available` = free + reclaimable page cache/slab; `free` being low is normal on Linux.
- Swap usage alone isn't bad; **active swapping** (`si`/`so` sustained) causes latency and is a problem.
- Memory leak: RSS/PSS grows steadily over hours/days without traffic-proportional load; confirm with `smem`/metrics and capture a profile if available.
- Page cache pressure can cause reclaim thrash; check `/proc/pressure/memory` (PSI: `some`/`full` avg10/60/300) if available.

## OOM kills

```bash
dmesg -T | grep -iE 'out of memory|oom-kill|killed process'
journalctl -k --since "1 hour ago" | grep -iE 'oom|killed process'
# cgroup v2 (containers / systemd slices)
cat /sys/fs/cgroup/<path>/memory.events   # oom, oom_kill counts
cat /sys/fs/cgroup/<path>/memory.max
cat /sys/fs/cgroup/<path>/memory.current
```

- Kernel OOM picks a victim by `oom_score` (`/proc/<pid>/oom_score`, adjusted by `oom_score_adj`); container limits can trigger cgroup OOM without a kernel-wide message.
- Exit code **137** in containers = SIGKILL, usually OOM (check `dmesg`/cgroup `memory.events`).
- Fixes: raise memory limit (after confirming it's not a leak), fix leak, reduce concurrency/cache size, set sane JVM/Go/Node heap limits, avoid memory-hungry sidecars.

## Container cgroup limits (cgroup v2)

```bash
cat /sys/fs/cgroup/memory.max
cat /sys/fs/cgroup/memory.current
cat /sys/fs/cgroup/memory.events
cat /sys/fs/cgroup/cpu.max          # "quota period" e.g. "50000 100000" = 0.5 CPU
cat /sys/fs/cgroup/cpu.stat         # nr_throttled, throttled_usec
cat /proc/pressure/cpu
```

- CPU throttling (`nr_throttled` rising, `throttled_usec`) shows the container is hitting its CPU quota even if host CPU is idle.
- Tools may report host memory/CPU inside containers; always check cgroup files or `docker stats` / `kubectl top pod` for container-level usage.

## Troubleshooting flow

| Observation | Likely direction |
| --- | --- |
| High load, low CPU, high wa | I/O or D-state (disk, NFS, network FS) → see disk/network refs |
| High us/sy with a top process | Runaway app, busy loop, GC, fork bomb → inspect process/threads, logs |
| High si/so, low available | Memory pressure/swap thrash → find top RSS, check leaks/limits |
| OOM messages / exit 137 | Memory limit or leak → cgroup events, heap profile |
| High st | Host contention → resize/migrate instance |
| Intermittent spikes | Cron jobs, backups, log rotation, traffic bursts, GC pauses → correlate timeline |
| Load rising but no CPU/mem | Check for many short-lived processes (`pidstat -w` context switches), zombies, or I/O wait |
