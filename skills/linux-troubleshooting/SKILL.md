---
name: linux-troubleshooting
description: Use when diagnosing Linux host or container performance and reliability issues, including CPU, memory, disk, I/O, networking, DNS, processes, systemd services, and tools like top, ps, free, df, iostat, ss, strace, tcpdump, and journalctl.
---

# Linux Troubleshooting

## When to use

- A host/VM/container is slow, unresponsive, out of memory, out of disk, or restarting
- Diagnosing high load, CPU saturation, memory leaks, OOM kills, disk/inode exhaustion, or I/O wait
- Network connectivity, DNS, packet loss, port, firewall, or TLS issues
- A systemd service or process is failing, crashing, or stuck
- Investigating logs, exit codes, signals, or resource limits

## First-principles workflow

1. **Define the symptom**: slow vs down, intermittent vs constant, which resource (CPU, memory, disk, network), since when, and what changed.
2. **Read-only sweep first** (fast, low risk):

   ```bash
   uptime; nproc
   free -h
   df -h; df -i
   vmstat 1 5
   ps -eo pid,ppid,user,stat,%cpu,%mem,rss,comm --sort=-%cpu | head -20
   systemctl --failed --no-pager
   journalctl -p err -b --no-pager | tail -50
   ip -br a; ip r
   ss -tulpn
   ```

3. **Correlate with time and changes**: recent deploys, config changes, cron jobs, traffic shifts, certificate/log rotation, kernel/package updates.
4. **Form a hypothesis and test it** with the specific tool for that resource (see references). Avoid changing things until you have evidence.
5. **Capture evidence** (command output, logs, metrics, a `tcpdump`/`strace` if needed) before restarting, killing, or deleting anything.
6. **Apply the smallest fix**, verify with the same signal that showed the problem, and check for side effects/recurrence.
7. **If it's a container**, check both the container's cgroup limits and the host; namespaces change what tools see.

## Guardrails

- **Read-only commands first.** Don't reboot, kill processes, or delete files before capturing evidence — you lose the chance to find the cause.
- **Prefer `SIGTERM` over `SIGKILL`.** `kill -9` prevents cleanup (temp files, locks, in-flight writes) and can corrupt data. Only force-kill a truly hung process, and never PID 1 in a container (it kills the container).
- **No destructive cleanups without confirmation**: avoid `rm -rf` on unknown paths, never truncate/delete files still held open by a process without understanding the effect, and prefer log rotation/vacuum commands over manual deletion.
- **Careful with `tcpdump`**: captures may contain credentials/PII and grow large; use `-c`, snaplen (`-s`), and `-w` with rotation, and clean up captures.
- **`strace`/`perf`/`tcpdump` add overhead** on production; keep runs short and scoped to a PID/port.
- **Container vs host**: `free`/`top` may show host values; check `/sys/fs/cgroup/...` for actual limits, and remember `ps` in a container only shows its namespace.
- **Don't change kernel/sysctl/limits** on a hunch; validate and persist changes via config management, not ad-hoc commands.
- **Use `sudo` deliberately**; confirm the host and user (`hostname`, `whoami`) before running privileged commands, especially in a multi-host fleet.
- **Package installs** on production need approval/connectivity; prefer already-installed tools and note missing ones.

## References

- `references/cpu-memory.md` — load average, CPU breakdown, memory pressure, OOM kills, cgroup limits, PSI
- `references/disk-and-filesystem.md` — disk/inode exhaustion, deleted open files, logs, I/O saturation, filesystem errors
- `references/network-and-dns.md` — interfaces, sockets, connectivity, DNS, packet capture, firewall, TLS
- `references/processes-and-systemd.md` — ps, signals, zombies, systemd/journalctl, limits, strace, cron, containers
