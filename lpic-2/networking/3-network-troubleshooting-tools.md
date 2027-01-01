# Network Troubleshooting Tools

## 1. Overview

Network troubleshooting is the process of finding and fixing network problems.

Common tools:

- `ping`: Test connectivity.
- `ip`: Check and configure network interfaces and routes.
- `ss`: Check listening ports and connections.
- `nmap`: Scan ports on authorized systems.
- `tcpdump`: Capture and analyze network traffic.
- `traceroute`: Find the network path to a destination.
- `curl`: Test HTTP/HTTPS services.

## 2. Troubleshooting Scenario

**Scenario:**

A web server has the following configuration:

- IP: `192.168.1.151`
- Netmask: `255.255.255.0`
- Web service: Nginx
- Port: `80/TCP`

The client cannot open `http://192.168.1.151`.

### On the Server

```bash
ip addr
sudo yum install nginx
sudo systemctl enable --now nginx
```

Test Nginx locally:

```bash
curl http://127.0.0.1
```

Check whether Nginx is listening:

```bash
sudo ss -lntp | grep ':80'
```

### On the Client

Test connectivity:

```bash
ping 192.168.1.151
ip addr
ip route
ping 127.0.0.1
```

`127.0.0.1` tests the local loopback interface, not the remote server.

If the client has an incorrect or missing IP address, configure a temporary address:

```bash
sudo ip addr add 192.168.1.155/24 dev ens33
```

Check the configuration:

```bash
ip addr show ens33
ping 192.168.1.151
```

Test the web service:

```bash
curl -I http://192.168.1.151
```

Scan TCP port 80:

```bash
nmap -sT -p 80 192.168.1.151
```

If the port is closed or filtered, continue troubleshooting on the server.

### Back on the Server

Check listening ports:

```bash
sudo ss -lntp
```

Check the firewall:

```bash
sudo firewall-cmd --list-all
```

Allow HTTP traffic with firewalld:

```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```

Alternatively, allow port 80:

```bash
sudo firewall-cmd --permanent --add-port=80/tcp
sudo firewall-cmd --reload
```

Test again from the client:

```bash
nmap -sT -p 80 192.168.1.151
curl -I http://192.168.1.151
```

Open the following address in the browser:

```text
http://192.168.1.151
```

## 3. Important Network Commands

### IP Configuration

```bash
ip addr
ip link
ip route
ip neigh
```

- `ip addr`: Show IP addresses.
- `ip link`: Show network interfaces.
- `ip route`: Show routing table.
- `ip neigh`: Show ARP/neighbour information.

### Ping

```bash
ping 192.168.1.151
ping -c 4 192.168.1.151
ping -I ens33 192.168.1.151
```

- `-c`: Send a specific number of packets.
- `-I`: Select the source interface.

### Check Listening Ports

Modern command:

```bash
sudo ss -tulnp
```

Legacy command:

```bash
netstat -tulnp
```

Options:

- `-t`: TCP
- `-u`: UDP
- `-l`: Listening sockets
- `-n`: Numeric addresses and ports
- `-p`: Show process information

### Nmap

```bash
nmap 192.168.1.151
nmap -sT -p 80 192.168.1.151
nmap -p 22,80,443 192.168.1.151
nmap -p- 192.168.1.151
nmap -sV -p 80 192.168.1.151
```

- `-sT`: TCP connect scan.
- `-p`: Select ports.
- `-p-`: Scan all TCP ports.
- `-sV`: Identify service versions.

Use Nmap only on systems and networks you own or have permission to test.

**Port states:**

- `open`: A service is accepting connections.
- `closed`: The host is reachable, but no service is listening on that port.
- `filtered`: A firewall or network device may be blocking the probe.

### Tcpdump

Capture real-time network traffic:

```bash
sudo tcpdump
```

Useful filters:

```bash
sudo tcpdump -i ens33
sudo tcpdump -i ens33 icmp
sudo tcpdump -i ens33 tcp port 80
sudo tcpdump -i ens33 host 192.168.1.151
sudo tcpdump -i ens33 src host 192.168.1.151
sudo tcpdump -i ens33 dst host 192.168.1.151
```

Save captured traffic:

```bash
sudo tcpdump -i ens33 -w capture.pcap
```

Read a capture file:

```bash
tcpdump -r capture.pcap
```

Useful options:

- `-i`: Select interface.
- `-n`: Do not resolve hostnames or service names.
- `-c`: Capture a specific number of packets.
- `-w`: Save packets to a file.
- `-r`: Read a capture file.

Wireshark can also analyze captured network traffic with a graphical interface.

### Traceroute

```bash
traceroute 192.168.1.151
tracepath 192.168.1.151
```

Shows the network path toward a destination.

### Curl

```bash
curl -I http://192.168.1.151
curl -v http://192.168.1.151
```

- `-I`: Show HTTP response headers.
- `-v`: Show detailed connection information.

## 4. Troubleshooting Checklist

When a web server is unreachable, check in this order:

1. **Interface:** Is the network interface UP?
2. **IP address:** Does the client have a correct IP address?
3. **Subnet:** Are client and server in the correct network?
4. **Routing:** Is there a valid route to the destination?
5. **Connectivity:** Can the client reach the server?
6. **Service:** Is Nginx running?
7. **Listening port:** Is Nginx listening on TCP port 80?
8. **Firewall:** Is HTTP traffic allowed?
9. **Packet capture:** Use tcpdump to inspect traffic.

## 5. Important Notes

- `ifconfig` and `netstat` are older tools. Prefer `ip` and `ss`.
- `ifconfig ens33:0` is an old interface-alias method. Prefer `ip addr add`.
- `ping` tests IP connectivity, not whether a web service is working.
- A successful local request to `127.0.0.1` does not prove remote access is working.
- Nmap showing `filtered` does not necessarily mean the server service is stopped.
- `tcpdump` captures packets; Wireshark provides graphical packet analysis.
- TCP port 80 is normally used by HTTP. HTTPS normally uses TCP port 443.
- Remove a temporary IP address when it is no longer needed:

```bash
sudo ip addr del 192.168.1.155/24 dev ens33
```

## 6. Practical Lab

Use two Linux VMs on the same virtual network:

1. Install and start Nginx on the server.
2. Configure IP addresses on both VMs.
3. Test connectivity with `ping`.
4. Check port 80 using `ss`.
5. Test the HTTP service using `curl`.
6. Inspect port 80 using Nmap.
7. Capture HTTP traffic using tcpdump.
8. Test firewall rules and observe the results.

**Goal:** Understand how to identify whether a network problem is related to IP configuration, routing, service status, listening ports, or firewall rules.
