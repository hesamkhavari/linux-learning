# Bandwidth Monitoring and Network Performance

## 1. Overview

Network performance monitoring helps identify where a network problem exists.

Main questions:
- Is the problem inside the local network (LAN)?
- Is the problem related to the Internet connection (WAN)?
- Is the router or ISP causing the issue?
- Which direction has lower bandwidth: upload or download?

Two important tools:

- `iperf3`: Tests bandwidth between two systems.
- `speedtest`: Tests Internet connection performance.

## 2. Check Network Configuration

Identify interfaces and IP addresses:

```bash
ip -br addr
ip route
ip -s link
```

Legacy command:

```bash
ifconfig
```

Check connectivity to the default gateway:

```bash
ping -c 5 192.168.1.1
```

Check Internet connectivity:

```bash
ping -c 5 8.8.8.8
```

Note: Replace the gateway address with your actual router IP.

## 3. Internet Speed Test – Ookla CLI

Ookla Speedtest CLI measures:

- Download bandwidth
- Upload bandwidth
- Latency
- Jitter
- Packet loss (when available)

Install the official Speedtest CLI using Ookla's Linux installation instructions.

Run a test:

```bash
speedtest
```

Show available nearby servers:

```bash
speedtest -L
```

Test using a specific server ID:

```bash
speedtest --server-id=10257
```

Show structured JSON output:

```bash
speedtest --format=json
```

Show readable JSON output:

```bash
speedtest --format=json-pretty
```

Useful options:

- `-L`: List nearby servers.
- `-s ID`: Select a server.
- `--format=json`: Export results as JSON.
- `--interface=eth0`: Select a network interface when supported.

Testing different servers can help compare different Internet routes.

For reliable comparisons, use the same server and repeat tests under similar conditions.

## 4. Legacy Python Speedtest CLI

The older Python tool is commonly called `speedtest-cli`.

Examples:

```bash
speedtest-cli --simple
speedtest-cli --list
speedtest-cli --server 10257
speedtest-cli --share
```

- `--simple`: Show ping, download, and upload.
- `--list`: List available servers.
- `--server`: Select a server.
- `--share`: Generate a result image link.

Note: `speedtest-cli` is not the same program as Ookla's official `speedtest`. Their options are different. Prefer the official Ookla CLI for new setups.

## 5. LAN Bandwidth Testing – iperf3

`iperf3` measures network throughput between two systems.

Install on both Linux systems:

```bash
sudo apt update
sudo apt install iperf3
```

### Server Mode

On the first system:

```bash
iperf3 -s
```

The server listens on TCP port `5201` by default.

### Client Mode

On the second system:

```bash
iperf3 -c 172.16.1.104
```

Replace the IP address with the actual server address.

### Reverse Test

Test the opposite direction:

```bash
iperf3 -c 172.16.1.104 -R
```

### Test Duration

Run a 30-second test:

```bash
iperf3 -c 172.16.1.104 -t 30
```

### Multiple Parallel Connections

```bash
iperf3 -c 172.16.1.104 -P 4
```

### Select Output Units

```bash
iperf3 -c 172.16.1.104 -f m
```

### JSON Output

```bash
iperf3 -c 172.16.1.104 -J
```

Important:
- The server and client must be able to communicate.
- Check the firewall if the connection fails.
- TCP port `5201` must be allowed for the default test.
- Run tests only between systems you own or are authorized to test.

## 6. LAN vs Internet Troubleshooting

Use the following workflow:

1. Check the local interface and IP configuration.
2. Ping the default gateway.
3. Test LAN throughput with `iperf3`.
4. Run an Internet speed test.
5. Compare results with another wired system.
6. Repeat tests using the same conditions.

### Basic Interpretation

| Result | Possible Cause |
|---|---|
| Poor `iperf3` result | LAN, Wi-Fi, cable, switch, NIC, or system limitation |
| Good `iperf3`, poor Internet speed | Router WAN, ISP, Internet route, or remote server |
| Poor gateway ping | Local network, Wi-Fi, cable, or router |
| Good gateway ping, poor external connectivity | Router WAN, ISP, or upstream route |
| Different results on Wi-Fi and Ethernet | Wireless signal, interference, or Wi-Fi capacity |

These results indicate possible causes, not definite diagnoses.

## 7. Important Network Performance Metrics

- **Bandwidth:** Maximum capacity of a network connection.
- **Throughput:** Actual data transfer rate.
- **Latency:** Time required for data to travel.
- **Jitter:** Variation in packet delay.
- **Packet Loss:** Packets that fail to reach their destination.
- **Download:** Data received by the client.
- **Upload:** Data sent by the client.

### Units

- Mbps: Megabits per second.
- MB/s: Megabytes per second.

Remember:

`1 Byte = 8 bits`

For example:

`100 Mbps = 12.5 MB/s` (theoretical maximum before overhead).

## 8. Important Troubleshooting Notes

- Compare Ethernet and Wi-Fi results separately.
- Use the same Speedtest server when comparing results.
- Close downloads and other bandwidth-heavy applications.
- Check whether other devices are using the network.
- Compare upload and download separately.
- Check interface errors and dropped packets with `ip -s link`.
- A speed test alone cannot identify the exact location of a network problem.
- High CPU usage can limit test results.
- `iperf3` measures the path between its two endpoints, not Internet speed.

## 9. Quick Command Reference

| Purpose | Command |
|---|---|
| Show interfaces | `ip -br addr` |
| Show routing table | `ip route` |
| Interface counters | `ip -s link` |
| Check gateway | `ping -c 5 GATEWAY_IP` |
| Internet speed test | `speedtest` |
| List Speedtest servers | `speedtest -L` |
| Select Speedtest server | `speedtest -s ID` |
| Start iperf3 server | `iperf3 -s` |
| Start iperf3 client | `iperf3 -c SERVER_IP` |
| Reverse bandwidth test | `iperf3 -c SERVER_IP -R` |
| 30-second test | `iperf3 -c SERVER_IP -t 30` |
| Four parallel streams | `iperf3 -c SERVER_IP -P 4` |

## Important Notes

- Use `iperf3` for LAN performance testing.
- Use Ookla `speedtest` for Internet performance testing.
- Different Speedtest results on different systems do not automatically prove a LAN problem.
- Repeat tests under controlled conditions before making a diagnosis.
