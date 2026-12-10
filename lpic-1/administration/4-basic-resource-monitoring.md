# Basic CPU and Memory Monitoring

## 1. System Performance and Bottlenecks

System performance depends on several resources:

- CPU: Processes and calculations.
- RAM: Running programs and active data.
- Storage: Reading and writing files.
- Network: Sending and receiving data.

A bottleneck happens when one resource limits overall performance.

Examples:
- High CPU usage: CPU-bound workload.
- Low available RAM: Memory pressure.
- High disk I/O wait: Storage may be slow or overloaded.
- Network congestion: Network bottleneck.

**Important:** The slowest component does not always determine total performance. The workload and resource interaction matter.

---

## 2. CPU Monitoring

### top

Displays running processes and system resource usage.

```bash
top
```

Useful keys inside top:

- `P`: Sort by CPU usage.
- `M`: Sort by memory usage.
- `1`: Show individual CPU cores.
- `q`: Quit.

### uptime

Shows system uptime and load averages.

```bash
uptime
```

Example:

```text
load average: 0.50, 0.80, 1.20
```

Values represent average system load over:

- 1 minute
- 5 minutes
- 15 minutes

Load average is not the same as CPU percentage. Compare it with the number of CPU cores.

```bash
nproc
```

### ps

Show processes and CPU/memory usage:

```bash
ps aux
ps -eo pid,comm,%cpu,%mem --sort=-%cpu
```

---

## 3. Memory Monitoring

### free

Shows RAM and Swap usage.

```bash
free
free -h
free -m
```

Important columns:

- `total`: Total memory.
- `used`: Used memory.
- `free`: Completely unused memory.
- `shared`: Shared memory.
- `buff/cache`: Buffers and cache.
- `available`: Estimated memory available for new applications without swapping.

**Important:** Do not calculate usable RAM by simply subtracting cache and buffers. Linux uses free memory for caching and can reclaim much of it when applications need memory. The `available` column is a better indicator.

### Check Memory Details

```bash
cat /proc/meminfo
```

Check Swap:

```bash
swapon --show
free -h
```

---

## 4. vmstat

`vmstat` reports process, memory, swap, I/O and CPU statistics.

```bash
vmstat
```

Show updates every second:

```bash
vmstat 1
```

Show five reports:

```bash
vmstat 1 5
```

Important columns:

| Column | Meaning |
|---|---|
| `r` | Runnable processes |
| `b` | Processes blocked |
| `swpd` | Used virtual memory (swap) |
| `si` | Memory swapped in |
| `so` | Memory swapped out |
| `bi` | Blocks received from a block device |
| `bo` | Blocks sent to a block device |
| `us` | User CPU time |
| `sy` | System CPU time |
| `id` | Idle CPU time |
| `wa` | I/O wait |
| `st` | Stolen CPU time in virtual machines |

**Important:** The first `vmstat` report contains averages since boot. Later reports show activity during the selected interval.

---

## 5. Cache, Buffers and Swap

### Cache

Linux uses RAM to cache frequently accessed data and files.

Cache can improve performance and much of it can be reclaimed when needed.

### Buffers

Buffers help manage data during I/O operations.

### Swap

Swap is disk space used as an extension of virtual memory.

Check Swap:

```bash
swapon --show
free -h
```

Useful information:

```bash
cat /proc/swaps
```

**Important:**

- RAM is much faster than SSD or HDD.
- SSD-backed swap is generally faster than HDD-backed swap.
- Heavy swapping can reduce system performance.
- Swap does not replace sufficient physical RAM.

---

## 6. Useful Commands Summary

| Command | Purpose |
|---|---|
| `top` | Monitor processes and CPU/RAM |
| `free -h` | Show memory usage |
| `vmstat 1 5` | Monitor system activity |
| `uptime` | Show uptime and load average |
| `nproc` | Show available CPU count |
| `ps aux` | List running processes |
| `swapon --show` | Show active Swap devices |
| `cat /proc/meminfo` | Show detailed memory information |
| `watch free -h` | Refresh memory statistics |

## Important Notes

- High CPU usage does not always mean a problem.
- High load average does not always mean CPU overload.
- Check `available` memory instead of only `free`.
- High `wa` in vmstat may indicate storage I/O pressure.
- Monitor CPU, memory, disk and network together.
