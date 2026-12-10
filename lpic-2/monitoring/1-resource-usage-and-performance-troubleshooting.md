# Resource Usage and Performance Troubleshooting

## 1. Performance Monitoring

Performance monitoring helps identify resource problems and system bottlenecks.

Main resources:

- CPU usage
- Memory usage
- Disk I/O
- Network I/O
- Process activity

A good troubleshooting process:

1. Identify the performance problem.
2. Collect system statistics.
3. Find the resource under pressure.
4. Identify the responsible process or service.
5. Apply a suitable fix.
6. Monitor the result.

---

## 2. Advanced CPU Monitoring

### mpstat

Displays CPU statistics.

Install:

```bash
sudo apt install sysstat
```

Show CPU statistics:

```bash
mpstat
```

Monitor every second:

```bash
mpstat 1 5
```

Show individual CPU cores:

```bash
mpstat -P ALL 1 5
```

### pidstat

Monitors resource usage by process.

CPU:

```bash
pidstat -u 1 5
```

Memory:

```bash
pidstat -r 1 5
```

Disk I/O:

```bash
pidstat -d 1 5
```

---

## 3. Advanced Memory Monitoring

### free

```bash
free -h
```

### vmstat

```bash
vmstat 1 5
```

Pay attention to:

- `si`: Swap in.
- `so`: Swap out.
- `r`: Runnable processes.
- `b`: Blocked processes.

Continuous swap activity may indicate memory pressure. Check it together with available RAM and process usage.

### sar

Memory statistics:

```bash
sar -r 1 5
```

Swap statistics:

```bash
sar -S 1 5
```

---

## 4. Disk I/O Monitoring

Disk performance problems can cause slow applications even when CPU usage is low.

### iostat

Install:

```bash
sudo apt install sysstat
```

Show CPU and disk statistics:

```bash
iostat
```

Extended disk statistics:

```bash
iostat -xz 1 5
```

Important fields:

- `r/s`: Read operations per second.
- `w/s`: Write operations per second.
- `rMB/s`: Read throughput.
- `wMB/s`: Write throughput.
- `await`: Average I/O request time.
- `%util`: Device utilization.

Interpretation depends on the device type. High `%util` alone does not always prove a bottleneck, especially with modern parallel storage devices.

### iotop

Shows processes performing disk I/O.

```bash
sudo apt install iotop
sudo iotop
```

Show processes performing I/O:

```bash
sudo iotop -o
```

---

## 5. Historical Performance Monitoring

### sar

`sar` collects and reports historical system activity when data collection is configured.

CPU:

```bash
sar -u 1 5
```

Memory:

```bash
sar -r 1 5
```

Disk:

```bash
sar -d 1 5
```

Network:

```bash
sar -n DEV 1 5
```

Check available historical reports:

```bash
sar -u
```

Data availability depends on the sysstat service and its collection configuration.

---

## 6. Stress Testing

Stress testing creates controlled workloads to observe system behavior under load.

It can help test:

- CPU performance
- Memory pressure
- Storage activity
- Process scheduling
- System stability

### stress vs stress-ng

| Tool | Description |
|---|---|
| `stress` | Simple workload generator |
| `stress-ng` | More advanced stress testing tool with many stressors and reporting options |

`stress-ng` supports CPU, memory, I/O, filesystem, process, socket and other stressors.

### Install stress-ng

Debian / Ubuntu:

```bash
sudo apt install stress-ng
```

Check version:

```bash
stress-ng --version
```

Show help:

```bash
stress-ng --help
```

### CPU Stress Test

Run one CPU worker for 30 seconds:

```bash
stress-ng --cpu 1 --timeout 30s --metrics-brief
```

### Memory Stress Test

Run one memory worker with a limited allocation:

```bash
stress-ng --vm 1 --vm-bytes 128M --timeout 30s --metrics-brief
```

### Combined CPU and Memory Test

```bash
stress-ng --cpu 1 --vm 1 --vm-bytes 128M --timeout 30s
```

Monitor the system in another terminal:

```bash
top
free -h
vmstat 1
```

**Important:** Always use a short timeout and a conservative memory allocation. Memory stress can trigger the Linux OOM killer if the system runs out of available memory and Swap.

Never run unrestricted stress tests on a production server or your main computer.

---

## 7. Troubleshooting Guide

| Symptom | Possible Cause | Useful Commands |
|---|---|---|
| High CPU usage | CPU-heavy process | `top`, `mpstat`, `pidstat` |
| Low available RAM | Memory pressure | `free`, `vmstat`, `pidstat -r` |
| Frequent swapping | Insufficient memory or heavy workload | `free`, `vmstat`, `sar -S` |
| High I/O wait | Storage I/O pressure | `vmstat`, `iostat`, `iotop` |
| Slow application | CPU, RAM, disk or network issue | `top`, `free`, `iostat`, `sar` |
| High system load | CPU or blocked I/O processes | `uptime`, `vmstat`, `top` |

## 8. Important Commands Summary

| Command | Purpose |
|---|---|
| `mpstat -P ALL 1 5` | Monitor individual CPU cores |
| `pidstat -u 1 5` | Monitor process CPU usage |
| `pidstat -r 1 5` | Monitor process memory usage |
| `iostat -xz 1 5` | Monitor disk I/O |
| `iotop -o` | Show processes doing disk I/O |
| `sar -u 1 5` | CPU statistics |
| `sar -r 1 5` | Memory statistics |
| `sar -d 1 5` | Disk statistics |
| `sar -n DEV 1 5` | Network statistics |
| `stress-ng --cpu 1 --timeout 30s` | Controlled CPU stress |
| `stress-ng --vm 1 --vm-bytes 128M --timeout 30s` | Controlled memory stress |

## Important Notes

- Do not diagnose performance using only CPU percentage.
- Compare CPU load with the number of available cores.
- Check memory availability and Swap activity together.
- Use iostat to investigate storage performance.
- Use pidstat to identify resource usage by process.
- Historical sar reports require configured data collection.
- Stress testing should be controlled and performed in a safe test environment.
