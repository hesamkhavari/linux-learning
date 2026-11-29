# IP Addressing and Network Protocols

## 1. What Is an IP Address?

An **IP (Internet Protocol) Address** is a logical address assigned to a network interface.

It identifies a device on an IP network and helps routers deliver packets to the correct destination.

There are two main versions:

- IPv4: 32-bit address.
- IPv6: 128-bit address.

## 2. IPv4 Address Structure

An IPv4 address contains 32 bits, divided into four 8-bit groups called octets.

Example:

```text
192.168.1.10
```

Binary representation:

```text
11000000.10101000.00000001.00001010
```

Each octet can have a value from 0 to 255.

The value of each bit:

```text
128  64  32  16  8  4  2  1
```

The total number of possible IPv4 addresses is:

```text
2^32 = 4,294,967,296
```

Not all addresses are available for normal host assignment. Some are reserved for special purposes.

## 3. Network ID and Host ID

An IPv4 address has two logical parts:

- **Network ID:** Identifies the network.
- **Host ID:** Identifies a host inside that network.

The subnet mask or prefix length defines where the network part ends and the host part begins.

Example:

```text
IP Address:  192.168.1.10
Subnet Mask: 255.255.255.0
CIDR:        /24
Network:     192.168.1.0
Host ID:     10
```

## 4. Subnet Mask and CIDR

A **Subnet Mask** identifies the network bits of an IPv4 address.

- Binary `1` bits represent the network portion.
- Binary `0` bits represent the host portion.

Example:

```text
IP:          192.168.1.10
Subnet Mask: 255.255.255.0
Binary Mask: 11111111.11111111.11111111.00000000
CIDR:        /24
```

**CIDR (Classless Inter-Domain Routing)** represents the network prefix using `/` followed by the number of network bits.

Common subnet masks:

| CIDR | Subnet Mask | Total Addresses | Traditional Usable Hosts |
|---|---|---:|---:|
| /8 | 255.0.0.0 | 16,777,216 | 16,777,214 |
| /16 | 255.255.0.0 | 65,536 | 65,534 |
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /30 | 255.255.255.252 | 4 | 2 |

For a traditional IPv4 subnet:

```text
Network Address
Usable Host Addresses
Broadcast Address
```

Example: `192.168.1.0/24`

- Network: `192.168.1.0`
- First usable: `192.168.1.1`
- Last usable: `192.168.1.254`
- Broadcast: `192.168.1.255`

The traditional usable-host formula is:

```text
2^(32 - prefix length) - 2
```

This formula excludes the network and broadcast addresses. Special cases such as `/31` point-to-point networks and `/32` host routes have different rules.

## 5. Subnetting

**Subnetting** divides a larger network into smaller networks.

Benefits:

- Better address management.
- Smaller broadcast domains.
- Improved network organization.
- Easier network administration.

Example:

Divide `192.168.1.0/24` into two equal subnets:

| Subnet | Network | Usable Range | Broadcast |
|---|---|---|---|
| 1 | 192.168.1.0/25 | .1 - .126 | .127 |
| 2 | 192.168.1.128/25 | .129 - .254 | .255 |

Each subnet has 128 total addresses and 126 traditional usable host addresses.

## 6. Default Gateway

A **Default Gateway** is usually a router interface that forwards traffic from a local network to other networks.

How does a computer decide where to send a packet?

1. It checks the destination IP against its routing table.
2. If a more specific route matches, it uses that route.
3. If no more specific route matches, it uses the default route.
4. It sends the packet to the next-hop gateway.

Example:

```text
IP Address:      192.168.1.10
Subnet Mask:     255.255.255.0
Default Gateway: 192.168.1.1
```

- Destination `192.168.1.20`: Directly reachable on the local subnet.
- Destination `8.8.8.8`: Sent through the default gateway, if no more specific route exists.

The routing table uses **Longest Prefix Match** to select the most specific matching route.

On IPv4 Ethernet networks, ARP resolves the gateway's IP address to its MAC address. IPv6 uses Neighbor Discovery (NDP).

## 7. IPv4 Address Classes

Historically, IPv4 used five address classes.

| Class | First Octet | Default Mask | Purpose |
|---|---|---|---|
| A | 1 - 126 | /8 | Large networks |
| B | 128 - 191 | /16 | Medium networks |
| C | 192 - 223 | /24 | Small networks |
| D | 224 - 239 | Not applicable | Multicast |
| E | 240 - 255 | Not applicable | Reserved / experimental |

Special cases:

- `127.0.0.0/8`: Loopback.
- `0.0.0.0`: Unspecified address; also used in contexts such as a default route.
- `255.255.255.255`: Limited broadcast.

**Important:** Classful addressing is historical. Modern networks use CIDR and variable-length prefixes instead of fixed Class A, B, and C masks.

## 8. Public and Private IPv4 Addresses

### Public IP

A public IP address is globally unique and can be routed on the public Internet, subject to routing and policy.

### Private IP

Private addresses are used inside local networks and are not routed across the public Internet.

RFC 1918 defines three private IPv4 ranges:

| Historical Class | Private Range | CIDR | Total Addresses |
|---|---|---|---:|
| A | 10.0.0.0 - 10.255.255.255 | 10.0.0.0/8 | 16,777,216 |
| B | 172.16.0.0 - 172.31.255.255 | 172.16.0.0/12 | 1,048,576 |
| C | 192.168.0.0 - 192.168.255.255 | 192.168.0.0/16 | 65,536 |

Private addresses can be reused by different organizations.

**NAT (Network Address Translation)** is commonly used to allow private IPv4 devices to communicate with the Internet through a public address.

Private does not mean invalid. It means the address is not globally routable on the public Internet.

## 9. Important Special IPv4 Addresses

| Range / Address | Purpose |
|---|---|
| 127.0.0.0/8 | Loopback |
| 169.254.0.0/16 | Link-local / APIPA |
| 0.0.0.0 | Unspecified address |
| 0.0.0.0/0 | Default route |
| 255.255.255.255 | Limited broadcast |
| 224.0.0.0/4 | Multicast |

`127.0.0.1` is commonly called localhost.

## 10. TCP, UDP and ICMP

### TCP (Transmission Control Protocol)

TCP is a connection-oriented transport-layer protocol.

Features:

- Reliable data delivery.
- Sequence numbers.
- Acknowledgments.
- Retransmission of lost data.
- Flow control.
- Congestion control.
- Ordered byte-stream delivery.

Common applications: SSH, HTTP/1.1, HTTPS, SMTP and FTP.

### UDP (User Datagram Protocol)

UDP is a connectionless transport-layer protocol.

Features:

- No built-in delivery guarantee.
- No built-in retransmission.
- No built-in sequencing.
- Low protocol overhead.
- No TCP-style connection setup.

Applications can implement their own reliability when needed.

Common applications: DNS, DHCP, VoIP and many streaming or real-time services.

### TCP vs UDP

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Delivery guarantee | Yes | No |
| Retransmission | Built-in | Not built-in |
| Ordering | Yes | Not guaranteed |
| Acknowledgments | Yes | No |
| Flow control | Yes | No TCP-style flow control |
| Overhead | Higher | Lower |

### ICMP (Internet Control Message Protocol)

ICMP is used for network control, error reporting and diagnostics.

It operates alongside IP at the network layer. It is not a TCP or UDP transport protocol.

Common ICMP messages:

- Echo Request.
- Echo Reply.
- Destination Unreachable.
- Time Exceeded.

Example:

```bash
ping 8.8.8.8
```

`ping` commonly uses ICMP Echo Request and Echo Reply messages.

**Important:** A failed ping does not always mean the destination is down. Firewalls may block ICMP.

## 11. IPv4 vs IPv6

| Feature | IPv4 | IPv6 |
|---|---|---|
| Address Size | 32 bits | 128 bits |
| Format | Decimal | Hexadecimal |
| Separator | Dot `.` | Colon `:` |
| Example | 192.168.1.10 | 2001:db8::10 |
| Address Space | 2^32 | 2^128 |
| Broadcast | Supported | No broadcast |
| Multicast | Supported | Supported |
| Address Resolution | ARP | Neighbor Discovery |
| Configuration | Manual / DHCP | Manual / SLAAC / DHCPv6 |

IPv6 has a much larger address space:

```text
2^128 ≈ 3.4 × 10^38 addresses
```

### IPv6 Address Compression

An IPv6 address contains eight groups of 16 bits.

Example:

```text
2001:0DB8:0000:0000:0000:0000:0000:0010
```

Compressed:

```text
2001:db8::10
```

Rules:

- Leading zeros in each group can be removed.
- `::` replaces one or more consecutive zero groups.
- `::` can appear only once in an address.

### Common IPv6 Address Types

| Type | Range / Example | Purpose |
|---|---|---|
| Global Unicast | 2000::/3 | Globally routable addresses |
| Link-Local | FE80::/10 | Communication on the local link |
| Unique Local | FC00::/7 | Private-like internal addressing |
| Loopback | ::1/128 | Local host |
| Unspecified | ::/128 | No specified address |
| Multicast | FF00::/8 | One-to-many communication |

IPv6 does not use broadcast addresses. Multicast and anycast provide other delivery methods.

## 12. Well-Known Ports

A port identifies a service or application endpoint on a host.

Port numbers range from `0` to `65535`.

IANA divides ports into three main ranges:

| Range | Name | Purpose |
|---|---|---|
| 0 - 1023 | System Ports | Well-known services |
| 1024 - 49151 | User Ports | Registered services |
| 49152 - 65535 | Dynamic / Private Ports | Commonly used as ephemeral client ports |

### Common Network Ports

| Port | Protocol | Service |
|---:|---|---|
| 20 | TCP | FTP Data (active mode) |
| 21 | TCP | FTP Control |
| 22 | TCP | SSH |
| 23 | TCP | Telnet |
| 25 | TCP | SMTP |
| 53 | TCP / UDP | DNS |
| 67 / 68 | UDP | DHCP Server / Client |
| 69 | UDP | TFTP |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 |
| 123 | UDP | NTP |
| 137 | UDP | NetBIOS Name Service |
| 138 | UDP | NetBIOS Datagram Service |
| 139 | TCP | NetBIOS Session Service |
| 143 | TCP | IMAP |
| 161 | UDP | SNMP |
| 389 | TCP / UDP | LDAP |
| 443 | TCP | HTTPS |
| 445 | TCP | SMB |
| 465 | TCP | SMTP over TLS |
| 514 | UDP | Syslog (traditional) |
| 587 | TCP | SMTP Submission |
| 636 | TCP | LDAPS |
| 993 | TCP | IMAPS |
| 995 | TCP | POP3S |
| 3389 | TCP / UDP | RDP |

Additional notes:

- HTTP/3 uses QUIC over UDP port 443.
- DNS commonly uses UDP, but TCP is also important.
- FTP uses additional data connections; passive mode uses negotiated ports.
- A port number alone does not guarantee that a service is running.

View the local service-name database:

```bash
cat /etc/services
```

## 13. Linux Network Commands

Modern Linux systems use **iproute2** for network configuration and diagnostics.

### Install Common Tools

Debian / Ubuntu:

```bash
sudo apt update
sudo apt install iproute2 iputils-ping traceroute dnsutils \
  net-tools netcat-openbsd curl
```

RHEL-based systems:

```bash
sudo dnf install iproute iputils traceroute bind-utils \
  net-tools nmap-ncat curl
```

### View Network Interfaces and IP Addresses

```bash
ip addr
ip address show
ip -br addr
ip link show
```

Show a specific interface:

```bash
ip addr show eth0
```

Show interface statistics:

```bash
ip -s link show eth0
```

### Enable or Disable an Interface

```bash
sudo ip link set eth0 up
sudo ip link set eth0 down
```

These commands change the current runtime state. Persistent configuration is normally managed by NetworkManager or the distribution's network configuration system.

### Add or Remove an IP Address

Temporary address configuration:

```bash
sudo ip addr add 192.168.1.20/24 dev eth0
sudo ip addr del 192.168.1.20/24 dev eth0
```

Use an unused address and the correct interface. These changes are not normally persistent after reboot.

### Routing Table

Display routes:

```bash
ip route
ip route show
```

Display the default gateway:

```bash
ip route show default
```

Check which route is used for a destination:

```bash
ip route get 8.8.8.8
```

Add a temporary default route:

```bash
sudo ip route add default via 192.168.1.1
```

Delete a route:

```bash
sudo ip route del default via 192.168.1.1
```

### Neighbor Table

Display the ARP / Neighbor table:

```bash
ip neigh
```

This displays IP-to-link-layer address information for reachable neighbors.

### Ping

Test network reachability:

```bash
ping 8.8.8.8
ping -c 4 8.8.8.8
ping -c 4 google.com
```

- `-c`: Number of packets to send.
- `Ctrl+C`: Stop a running ping.

### Traceroute

Show the network path to a destination:

```bash
traceroute 8.8.8.8
```

Alternative:

```bash
tracepath 8.8.8.8
```

Traceroute uses TTL / Hop Limit behavior to discover intermediate routers. Some routers do not respond, so `*` does not always indicate a routing failure.

### DNS Tools

Query DNS records:

```bash
dig example.com
dig example.com A
dig example.com AAAA
dig example.com MX
dig example.com NS
```

Query a specific DNS server:

```bash
dig @8.8.8.8 example.com
```

Simplified DNS lookup:

```bash
host example.com
```

Check system name resolution:

```bash
getent hosts example.com
```

### Check Open Ports and Connections

Modern replacement for `netstat`:

```bash
ss -tuln
ss -tunap
```

Options:

- `-t`: TCP.
- `-u`: UDP.
- `-l`: Listening sockets.
- `-n`: Numeric output.
- `-a`: All sockets.
- `-p`: Process information (may require elevated privileges).

### Test a TCP Port

Using Netcat:

```bash
nc -vz example.com 443
```

Test a local service:

```bash
nc -vz 127.0.0.1 22
```

### Test HTTP / HTTPS

```bash
curl -I https://example.com
```

Display DNS and connection details:

```bash
curl -v https://example.com
```

### NetworkManager

On systems using NetworkManager:

```bash
nmcli device status
nmcli connection show
nmcli device show
```

Restart NetworkManager only when appropriate:

```bash
sudo systemctl restart NetworkManager
```

This may temporarily interrupt network connectivity.

## 14. Legacy Networking Commands

Older Linux courses and systems may use these commands:

| Legacy Command | Modern Alternative |
|---|---|
| `ifconfig` | `ip addr`, `ip link` |
| `route` | `ip route` |
| `arp` | `ip neigh` |
| `netstat` | `ss` |

The legacy commands are commonly provided by the `net-tools` package.

They are useful to recognize, but `iproute2` is preferred on modern Linux systems.

## 15. Basic Network Troubleshooting

A useful troubleshooting order:

1. Check the network interface.
2. Check the IP address and subnet prefix.
3. Check the routing table and default gateway.
4. Test the local gateway.
5. Test an external IP address.
6. Test DNS resolution.
7. Test the required service port.

Example:

```bash
ip -br addr
ip route
ip neigh
ping -c 4 192.168.1.1
ping -c 4 8.8.8.8
dig example.com
ss -tuln
```

Common symptoms:

| Symptom | Possible Cause |
|---|---|
| No IP address | DHCP or interface problem |
| Gateway unreachable | Local network or gateway problem |
| External IP unreachable | Routing, firewall or ISP problem |
| IP works but domain fails | DNS problem |
| Host reachable but service unavailable | Service or port problem |

**Important:** Troubleshoot one layer at a time. A successful ping does not prove that every application service is working.

## Important Notes

- IPv4 uses 32-bit addresses; IPv6 uses 128-bit addresses.
- The subnet mask or prefix length separates network and host bits.
- CIDR is the modern addressing method.
- The routing table determines where packets are sent.
- The default gateway is used when no more specific route matches.
- ARP resolves IPv4 neighbors; IPv6 uses Neighbor Discovery.
- TCP provides reliable, ordered delivery.
- UDP has lower overhead and no built-in delivery guarantee.
- ICMP is used for control messages and diagnostics.
- Private IPv4 ranges are defined by RFC 1918.
- Use `ip` and `ss` instead of relying on legacy `ifconfig` and `netstat`.
- Use `dig`, `host` and `getent` for DNS troubleshooting.
