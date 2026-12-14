# Disk I/O Monitoring and Troubleshooting

## 1. Disk I/O Basics

Disk I/O means reading data from and writing data to storage devices.

Important performance metrics:

| Metric | Meaning |
|---|---|
| IOPS | Number of I/O operations per second |
| Throughput | Amount of data transferred per second |
| Latency | Time required to complete an I/O request |
| Queue Length | Number of pending I/O requests |
| I/O Wait | CPU idle time while disk I/O is pending |

### IOPS

IOPS means Input/Output Operations Per Second.

It measures how many read and write operations a storage device can handle per second.

### Latency and Wait Time

Latency is the time required to complete an I/O request.

High latency can make applications slow, especially when they perform many small disk operations.

### Load Average

Load Average shows the average number of tasks that are running or waiting for CPU time, including tasks in uninterruptible sleep (often waiting for I/O).

It is not a disk request counter.

Check load average:

```bash
uptime
```

The three values represent:

- 1-minute average
- 5-minute average
- 15-minute average

Compare load average with the number of CPU cores:

```bash
nproc
```

**Important:** Load Average alone cannot tell you whether a disk needs replacement. Check CPU, memory, disk latency and workload together.

---

## 2. Install Monitoring Tools

Install sysstat:

```bash
sudo apt update
sudo apt install sysstat
```

Install iotop:

```bash
sudo apt install iotop
```

These tools provide disk and system performance statistics.

---

## 3. iostat

`iostat` reports CPU and disk I/O statistics.

Basic usage:

```bash
iostat
```

Show extended disk statistics:

```bash
iostat -x
```

Monitor every second, five reports:

```bash
iostat -xz 1 5
```

Skip the first report (since boot):

```bash
iostat -xz -y 1 5
```

Monitor a specific device:

```bash
iostat -xz 1 5 sda
```

Important fields:

| Field | Meaning |
|---|---|
| `r/s` | Read requests per second |
| `w/s` | Write requests per second |
| `rkB/s` | Read throughput |
| `wkB/s` | Write throughput |
| `await` | Average I/O request time in milliseconds |
| `r_await` | Average read request time |
| `w_await` | Average write request time |
| `aqu-sz` | Average I/O queue length |
| `%util` | Time during which I/O requests were issued |

### Important Notes

- High `await` can indicate slow I/O.
- High `aqu-sz` can indicate queued requests.
- High `%util` may indicate device saturation.
- Interpret these values together, not separately.

On modern SSDs and RAID devices, `%util` alone does not show the actual performance limit because these devices can process requests in parallel.

---

## 4. iotop

`iotop` shows which processes are performing disk I/O.

Run:

```bash
sudo iotop
```

Show only processes performing I/O:

```bash
sudo iotop -o
```

Useful information:

- Process ID
- User
- Disk read rate
- Disk write rate
- Total I/O activity

Use `iotop` to identify processes that generate heavy disk activity.

---

## 5. sar

`sar` collects and reports historical system activity.

Show disk I/O statistics:

```bash
sar -d 1 10
```

This displays ten reports at one-second intervals.

Show CPU statistics:

```bash
sar -u 1 10
```

Show memory statistics:

```bash
sar -r 1 10
```

Show historical disk statistics:

```bash
sar -d
```

Historical data requires sysstat data collection to be enabled and configured.

**Important:** `sar 1 10` without `-d` reports CPU activity, not disk statistics.

---

## 6. lsof (List Open Files)

`lsof` displays open files and the processes using them.

In Linux, many resources are represented as files, including devices and network sockets.

List open files:

```bash
sudo lsof
```

Show files opened by a user:

```bash
sudo lsof -u hesam
```

Show files opened by a process:

```bash
sudo lsof -p PID
```

Show processes using a file:

```bash
sudo lsof /var/log/syslog
```

Show files opened under a directory:

```bash
sudo lsof +D /var/log
```

Show files associated with a filesystem:

```bash
sudo lsof /mnt/data
```

**Note:** `lsof +D` recursively scans a directory and can be expensive on large directory trees.

---

## 7. Disk I/O and CPU Wait

The `wa` value in `top` represents CPU I/O wait.

Run:

```bash
top
```

Look at the CPU summary:

```text
%Cpu(s): ... wa
```

A high `wa` value can indicate that CPU cores are idle while disk I/O requests are outstanding.

However, `top` does not identify the exact cause.

Use these tools together:

```bash
top
iostat -xz 1 5
sudo iotop -o
```

This helps identify:

- Whether I/O wait is high.
- Which storage device has high latency.
- Which processes generate disk activity.

---

## 8. Linux I/O Pressure Statistics

Linux provides Pressure Stall Information (PSI).

Check I/O pressure:

```bash
cat /proc/pressure/io
```

Example:

```text
some avg10=1.20 avg60=0.80 avg300=0.50 total=...
full avg10=0.10 avg60=0.05 avg300=0.02 total=...
```

- `some`: At least one task is stalled waiting for I/O.
- `full`: All non-idle tasks are stalled waiting for I/O.
- `avg10`, `avg60`, `avg300`: Pressure averages over different time windows.

PSI helps measure how much system work is delayed by resource pressure.

---

## 9. Stress Testing with stress-ng

`stress-ng` can generate controlled disk workloads.

Check available HDD options:

```bash
stress-ng --help
```

Run a short HDD stress test:

```bash
stress-ng --hdd 1 --timeout 30s --metrics-brief
```

Run two HDD workers:

```bash
stress-ng --hdd 2 --timeout 30s --metrics-brief
```

Monitor disk activity in another terminal:

```bash
iostat -xz 1
```

```bash
sudo iotop -o
```

**Important:**

- Run stress tests only in a test VM.
- Use short timeouts and limited workers.
- HDD stress can generate substantial disk writes.
- Avoid unrestricted stress tests on production systems.
- A stress test is not a reliable benchmark for comparing different storage devices.

---

## 10. Improving Disk Performance

Possible solutions depend on the actual bottleneck.

### Storage Types

| Storage | Characteristics |
|---|---|
| HDD | Mechanical disk with rotating platters |
| SATA SSD | Flash storage with lower latency than HDD |
| NVMe SSD | High-performance storage using PCIe |

### Other Solutions

- Replace a slow HDD with an SSD when appropriate.
- Use RAID when its performance or availability benefits match the workload.
- Check disk health and hardware errors.
- Reduce unnecessary disk writes.
- Optimize applications and database queries.
- Monitor filesystem space and storage utilization.
- Identify processes generating excessive I/O.

**Important:** RAID does not automatically reduce latency. Its benefits depend on the RAID level, workload and storage configuration. RAID is also not a backup.

---

## 11. Troubleshooting Workflow

When a Linux system becomes slow:

1. Check system load:

```bash
uptime
```

2. Check CPU and I/O wait:

```bash
top
```

3. Check disk latency and queue:

```bash
iostat -xz 1 5
```

4. Identify processes generating I/O:

```bash
sudo iotop -o
```

5. Check open files:

```bash
sudo lsof -u hesam
```

6. Check I/O pressure:

```bash
cat /proc/pressure/io
```

7. Compare results and identify the actual bottleneck before changing hardware.

---

## 12. Important Commands Summary

| Command | Purpose |
|---|---|
| `uptime` | Show uptime and load average |
| `nproc` | Show CPU count |
| `top` | Monitor CPU and processes |
| `iostat -xz 1 5` | Monitor disk I/O |
| `iotop -o` | Identify processes doing I/O |
| `sar -d 1 10` | Report disk activity |
| `lsof` | List open files |
| `lsof -u USER` | Show files opened by a user |
| `swapon --show` | Show active Swap devices |
| `cat /proc/pressure/io` | Show I/O pressure |
| `stress-ng --hdd 1 --timeout 30s` | Generate a limited HDD workload |

## Important Notes

- IOPS measures operations per second, not data transfer speed.
- Latency measures the time required to complete I/O requests.
- `await` includes both queue time and service time.
- `iostat` can provide interval-based reports.
- `sar -d` is useful for historical disk analysis when data collection is configured.
- `iotop` helps identify processes generating disk I/O.
- Load Average does not measure disk activity directly.
- Never replace a disk based only on Load Average or CPU I/O wait.
