# Network I/O Monitoring and Troubleshooting

## 1. Overview

Network I/O monitoring helps administrators understand network traffic and detect performance problems.

Main goals:
- Identify network interfaces.
- Monitor real-time traffic.
- Check historical network usage.
- Find high-bandwidth connections.
- Monitor packet errors and drops.
- Investigate unusual network activity.

## 2. Identify Network Interfaces

```bash
ip -br link
ip -br addr
ip addr show
ip link show
ip -s link
```

- `ip -br link`: Show interfaces in a short format.
- `ip -br addr`: Show interface addresses.
- `ip -s link`: Show packet counters, errors, and drops.

Legacy commands:

```bash
ifconfig
ifconfig -a
```

`ifconfig` is part of the older net-tools package. Prefer the `ip` command.

## 3. Real-Time Network Monitoring

### iftop – Monitor Bandwidth by Connection

Shows network bandwidth usage for individual connections.

```bash
sudo apt install iftop
sudo iftop
sudo iftop -i eth0
sudo iftop -n -P
```

- `-i`: Select an interface.
- `-n`: Do not resolve hostnames.
- `-P`: Show port numbers.

Useful for finding connections that consume high bandwidth.

### nload – Monitor Interface Traffic

Shows incoming and outgoing traffic as a live graph.

```bash
sudo apt install nload
nload
nload eth0
```

- Incoming: Received traffic.
- Outgoing: Transmitted traffic.

Useful for checking total interface bandwidth.

### Other Useful Tools

```bash
ip -s link
watch -n 1 'ip -s link'
```

`watch` repeats a command at a fixed interval.

## 4. Historical Network Statistics

### sar – Network Statistics

Part of the `sysstat` package.

```bash
sudo apt install sysstat
```

Real-time statistics:

```bash
sar -n DEV 1 5
```

Show network device statistics every second, five times.

Error statistics:

```bash
sar -n EDEV 1 5
```

Protocol statistics:

```bash
sar -n TCP,ETCP,UDP 1 5
```

Historical statistics:

```bash
sar -n DEV -f /var/log/sysstat/sa15
```

The file name and location depend on the distribution.

Important fields:
- `rxkB/s`: Received data per second.
- `txkB/s`: Transmitted data per second.
- `rxpck/s`: Received packets per second.
- `txpck/s`: Transmitted packets per second.
- `rxerr/s`: Receive errors per second.
- `txerr/s`: Transmit errors per second.
- `rxdrop/s`: Received packets dropped per second.

Note: Historical reports require data collection to be enabled and running.

### vnstat – Traffic History

Stores network traffic statistics over time.

```bash
sudo apt install vnstat
sudo systemctl enable --now vnstat
```

Useful commands:

```bash
vnstat
vnstat -i eth0
vnstat -d
vnstat -h
vnstat -m
vnstat -y
vnstat --live
```

- `-d`: Daily statistics.
- `-h`: Hourly statistics.
- `-m`: Monthly statistics.
- `-y`: Yearly statistics.
- `--live`: Live traffic monitoring.

Note: vnStat starts collecting data after its service is running.

## 5. Network Statistics and Connections

### ss – Modern Socket Statistics

```bash
ss -s
ss -tuna
ss -tuln
sudo ss -tulpn
```

Options:
- `-t`: TCP sockets.
- `-u`: UDP sockets.
- `-l`: Listening sockets.
- `-n`: Numeric addresses and ports.
- `-a`: All sockets.
- `-p`: Show associated processes (usually requires root).

Find connections related to DNS port 53:

```bash
sudo ss -tulnp | grep ':53'
```

A port appearing in the output does not automatically mean a security problem. Check the process, service, listening address, and whether the service is expected.

### netstat – Legacy Tool

Install if needed:

```bash
sudo apt install net-tools
```

Useful commands:

```bash
netstat -ie
netstat -s
netstat -tuna
```

- `-ie`: Interface information.
- `-s`: Protocol statistics.
- `-tuna`: TCP and UDP sockets, numeric addresses, all sockets.

Prefer `ss` and `ip` on modern Linux systems.

## 6. Additional Troubleshooting Commands

### Check Connectivity

```bash
ping -c 5 8.8.8.8
```

Checks reachability, latency, and packet loss.

### Check Interface Details

```bash
sudo ethtool eth0
sudo ethtool -S eth0
```

Shows link information and hardware/interface statistics. Supported fields depend on the driver.

### Check Socket Summary

```bash
ss -s
```

Shows a summary of socket usage.

### Check Network Interface Counters

```bash
ip -s link show dev eth0
```

Useful for checking errors and dropped packets.

## 7. Understanding Network Traffic

Important terms:

- **Bandwidth:** Maximum data transfer capacity.
- **Throughput:** Actual data transferred over time.
- **Latency:** Time required for data to travel.
- **Packet Loss:** Packets that do not reach their destination.
- **RX:** Incoming traffic.
- **TX:** Outgoing traffic.
- **Errors:** Packets or frames that could not be processed correctly.
- **Drops:** Packets discarded by the network stack or interface.

High traffic does not always mean a problem. Compare traffic with normal usage, interface capacity, and application requirements.

## 8. DoS and DDoS

### DoS – Denial of Service

A DoS attack attempts to make a service unavailable by overwhelming its resources or network capacity.

Possible effects:
- High network traffic.
- Increased CPU or memory usage.
- Slow response times.
- Dropped connections.
- Service unavailability.

### DDoS – Distributed Denial of Service

A DDoS attack has the same general goal, but traffic comes from multiple distributed sources.

**Main difference:**
- DoS: Usually one source or a limited number of sources.
- DDoS: Multiple distributed sources.

Network monitoring tools can help identify unusual traffic patterns, but tools such as `nload` and `iftop` alone cannot confirm an attack.

## 9. Basic Troubleshooting Workflow

1. Identify the network interface.
2. Check interface status and IP configuration.
3. Review RX/TX counters.
4. Check errors and dropped packets.
5. Monitor real-time bandwidth with `iftop` or `nload`.
6. Check historical usage with `sar` or `vnstat`.
7. Review active sockets with `ss`.
8. Compare results with normal network usage.
9. Investigate the responsible service or application.

## 10. Quick Command Reference

| Purpose | Command |
|---|---|
| List interfaces | `ip -br link` |
| Show IP addresses | `ip -br addr` |
| Interface counters | `ip -s link` |
| Live bandwidth by connection | `sudo iftop` |
| Live interface graph | `nload` |
| Historical network statistics | `sar -n DEV` |
| Network traffic history | `vnstat` |
| Socket summary | `ss -s` |
| Show TCP/UDP sockets | `ss -tuna` |
| Protocol statistics | `netstat -s` |
| Interface hardware statistics | `sudo ethtool -S eth0` |
| Check connectivity | `ping -c 5 8.8.8.8` |

## Important Notes

- `iftop` shows bandwidth usage by connection; `nload` shows total interface traffic.
- `sar` and `vnstat` are useful for historical analysis.
- `ping` checks connectivity and latency, not actual bandwidth.
- `top` mainly monitors CPU and memory, not network bandwidth.
- High traffic or many open ports do not automatically indicate an attack.
- Always compare network statistics with a normal baseline.
