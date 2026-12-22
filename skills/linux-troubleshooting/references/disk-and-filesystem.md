# Disk and Filesystem

## Space and inodes

```bash
df -hT                          # space per filesystem
df -i                           # inode usage
lsblk
findmnt
du -xh --max-depth=1 / 2>/dev/null | sort -h | tail -20
ncdu /path                      # interactive if installed
```

- `df -h` shows space, `df -i` shows inodes. "No space left on device" with free space usually means **inode exhaustion** (many small files: sessions, cache, mail queue, logs).
- `du` skips deleted-but-open files and different filesystems unless flags allow; `-x` stays on one filesystem.

Find big files/directories:

```bash
find / -xdev -type f -size +500M -exec ls -lh {} + 2>/dev/null
du -sh /var/log/* /var/lib/* 2>/dev/null | sort -h | tail
# Count files per top-level dir to spot inode hogs
for d in /var/*; do printf '%8d %s\n' "$(find "$d" -xdev 2>/dev/null | wc -l)" "$d"; done | sort -n | tail
```

## Deleted files still held open

A process can hold a deleted file open; space isn't reclaimed until it closes.

```bash
lsof +L1                        # files with link count 0 (deleted, still open)
lsof | grep -i deleted | head
```

Fix by restarting/reloading the owning service, or truncating the file descriptor as a last resort (`: > /proc/<pid>/fd/<fd>` — understand the process first). Don't `rm` a file a process is still writing to and expect space back.

## Logs and journal

```bash
journalctl --disk-usage
journalctl --vacuum-time=7d
journalctl --vacuum-size=500M
du -sh /var/log/* | sort -h
logrotate -d /etc/logrotate.conf      # debug rotation config
systemctl status systemd-journald
```

- Prefer `journalctl --vacuum-*` and logrotate over deleting files; configure `SystemMaxUse=` in `/etc/systemd/journald.conf`.
- Container logs can balloon: Docker json-file logs (`/var/lib/docker/containers/*/*-json.log`) or containerd/kubelet logs; configure rotation/limits and use `docker system df`/`crictl` to check image/container usage.
- `: > /var/log/big.log` truncates safely if the process holds the file open by path (use with care; the app may not like it) — logrotate `copytruncate` is the managed way.

## I/O saturation

```bash
iostat -xz 1 5          # %util, r/s w/s, rkB/s wkB/s, await, aqu-sz (sysstat)
iotop -oPa              # top I/O processes (root)
pidstat -d 1 5          # per-process disk I/O (sysstat)
vmstat 1 5              # wa column
cat /proc/pressure/io   # PSI: some/full avg10/60/300
dmesg -T | tail -50     # I/O errors, resets, timeouts
```

- High `%util` + high `await` = saturated device; `aqu-sz` (queue length) confirms queueing.
- `await` much higher than normal on network storage (EBS/NFS) can indicate throttling or noisy neighbors.
- EBS gp2/gp3 burst limits, IOPS/throughput caps, and instance EBS bandwidth can throttle; check cloud metrics.

## Filesystem errors and read-only remounts

- Kernel messages: `dmesg -T | grep -iE 'ext4|xfs|btrfs|i/o error|remount|read-only'`; `journalctl -k -p err -b`.
- A filesystem remounted read-only after errors needs investigation before `fsck` (offline/unmounted; follow provider runbooks; snapshot first).
- Check `mount | grep ' ro,'` and `findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS`.
- NFS hangs show D-state processes and high load; check `nfsstat`, mount options (`hard` vs `soft`), and network reachability to the NFS server.

## Safe cleanup checklist

- [ ] Confirm the filesystem and directory before deleting anything (`df -h`, `findmnt`).
- [ ] Prefer managed operations: `journalctl --vacuum-*`, logrotate, package cache clean (`apt-get clean`, `dnf clean all`), container/image prune with retention.
- [ ] Check for open deleted files (`lsof +L1`) before blaming `du`.
- [ ] Don't delete active database/WAL files, `/var/lib/kubelet`, or container runtime state to "free space".
- [ ] After cleanup, verify `df -h` and `df -i` improved, and the service still works.
