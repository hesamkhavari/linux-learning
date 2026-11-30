# Basic Network Troubleshooting

## 1. Network Interface Management

A network interface connects a Linux system to a network.

Modern Linux systems use `ip` commands. Older systems may use `ifconfig`.

### View Interfaces

```bash
ip link show
ip addr show
ip -br addr
ip -s link show
```

Legacy commands:

```bash
ifconfig
ifconfig -a
```

### Enable and Disable an Interface

```bash
sudo ip link set eth0 down
sudo ip link set eth0 up
```

Legacy:

```bash
sudo ifconfig eth0 down
sudo ifconfig eth0 up
```

### Add and Remove an IP Address

```bash
sudo ip addr add 192.168.1.110/24 dev eth0
sudo ip addr del 192.168.1.110/24 dev eth0
```

### Restart Network Configuration

The command depends on the network manager and Linux distribution.

```bash
sudo systemctl restart NetworkManager
```

On systems using the legacy networking service:

```bash
sudo systemctl restart networking
```

Older SysV-style command:

```bash
sudo /etc/init.d/networking restart
```

**Note:** Restarting networking or disabling an interface may disconnect an SSH session.

### Add and Remove Virtual Interfaces

```bash
sudo ip link add dummy0 type dummy
sudo ip link set dummy0 up
sudo ip link delete dummy0
```

Physical interfaces are not normally added or removed with these commands.

---

## 2. IP Configuration and Routing

A routing table tells Linux where to send network packets.

### View IP Addresses

```bash
ip addr show
ip -br addr
```

### View the Routing Table

```bash
ip route
ip route show
ip route get 8.8.8.8
```

Legacy commands:

```bash
route -n
netstat -rn
```

### Add and Remove Routes

Add a route:

```bash
sudo ip route add 10.10.0.0/16 via 172.16.1.1
```

Delete a route:

```bash
sudo ip route del 10.10.0.0/16
```

Add a default route:

```bash
sudo ip route add default via 172.16.1.1
```

Replace the default route:

```bash
sudo ip route replace default via 172.16.1.1
```

Delete the default route:

```bash
sudo ip route del default
```

Legacy commands:

```bash
sudo route add default gw 172.16.1.1
sudo route del default
```

**Important:** Use `ip route replace` when you want to change an existing default route without deleting it first.

---

## 3. Network Troubleshooting Tools

### ping

Tests network reachability using ICMP.

```bash
ping 127.0.0.1
ping 172.16.1.1
ping 8.8.8.8
ping -c 4 8.8.8.8
```

- `127.0.0.1`: Tests the local TCP/IP stack.
- Gateway: Tests connectivity to the local router.
- Public IP: Tests connectivity to an external IP address.

A failed ping does not always mean the destination is unreachable. Firewalls may block ICMP.

### host

Performs DNS lookups.

```bash
host example.com
host 8.8.8.8
```

### dig

Provides detailed DNS information.

```bash
dig example.com
dig example.com A
dig example.com AAAA
dig @8.8.8.8 example.com
```

### getent

Checks name resolution using the system's configured name service.

```bash
getent hosts example.com
```

### traceroute / tracepath

Shows the network path to a destination.

```bash
traceroute 8.8.8.8
tracepath 8.8.8.8
```

### ip neigh

Displays the ARP/neighbor table.

```bash
ip neigh show
ip neigh flush dev eth0
```

`ip neigh` is the modern tool for viewing and managing neighbor entries.

### ethtool

Displays Ethernet link and hardware information.

```bash
sudo ethtool eth0
sudo ethtool -i eth0
```

Useful for checking link status, speed, duplex and driver information.

---

## 4. Socket and Connection Monitoring

### Modern Tool: ss

`ss` displays socket information and is the modern replacement for many `netstat` tasks.

```bash
ss -t
ss -u
ss -l
ss -a
ss -n
ss -tuln
sudo ss -tulpn
```

Common options:

- `-t`: TCP sockets
- `-u`: UDP sockets
- `-l`: Listening sockets
- `-a`: All sockets
- `-n`: Numeric addresses and ports
- `-p`: Show process information

### Legacy Tool: netstat

```bash
netstat -n
netstat -utn
netstat -utan
netstat -tua
netstat -rn
```

`netstat` is part of the older net-tools package. Prefer `ss` and `ip` on modern systems.

---

## 5. Network Driver and Kernel Module Troubleshooting

Linux uses kernel modules to support hardware devices.

### List Loaded Modules

```bash
lsmod
lsmod | grep e1000
```

### Get Module Information

```bash
modinfo e1000
```

### Load a Module

```bash
sudo modprobe e1000
```

### Remove a Module

```bash
sudo modprobe -r e1000
```

Legacy command:

```bash
sudo rmmod e1000
```

**Important:** Do not unload a network driver while an active interface depends on it. It may disconnect the network. `modprobe -r` is generally preferred because it handles module dependencies.

---

## 6. NetworkManager Troubleshooting

Many modern Linux distributions use NetworkManager.

### Check Devices

```bash
nmcli device status
nmcli device show
```

### View Connections

```bash
nmcli connection show
nmcli connection show --active
```

### Activate or Deactivate a Connection

```bash
sudo nmcli connection up "Wired connection 1"
sudo nmcli connection down "Wired connection 1"
```

### Check Network Connectivity

```bash
nmcli networking connectivity
nmcli networking connectivity check
```

---

## 7. Logs and Troubleshooting

Check network-related system logs:

```bash
journalctl -u NetworkManager
journalctl -b
dmesg | grep -i eth
dmesg | grep -i network
```

Follow logs in real time:

```bash
sudo journalctl -fu NetworkManager
```

---

## 8. Practical Scenario: Changing the Default Gateway

### Network Setup

| Device | IP Address |
|---|---|
| Localhost interface | `192.168.1.110/24` |
| Same interface | `172.16.1.110/16` |
| Local network gateway | `192.168.1.1/24` |
| Router | `172.16.1.1/16` |
| Internet test addresses | `8.8.8.8`, `4.2.2.4` |

Assume both IP addresses are configured on `eth0`.

### Step 1: Check Interfaces

```bash
ip addr show eth0
ip link show eth0
```

### Step 2: Check the Routing Table

```bash
ip route
```

### Step 3: Test Local Gateways

```bash
ping -c 4 192.168.1.1
ping -c 4 172.16.1.1
```

### Step 4: Test External Connectivity

```bash
ping -c 4 8.8.8.8
```

### Step 5: Change the Default Gateway

```bash
sudo ip route replace default via 172.16.1.1 dev eth0
```

### Step 6: Verify the New Route

```bash
ip route
ip route get 8.8.8.8
```

The default route should now use `172.16.1.1`.

### Step 7: Test Again

```bash
ping -c 4 8.8.8.8
ping -c 4 4.2.2.4
```

**Note:** These commands make a runtime change. Configure the default gateway in NetworkManager or the system's network configuration to make it persistent.

---

## 9. Basic Troubleshooting Workflow

When a Linux system cannot connect to the network, check these items in order:

1. **Interface:** Is the network interface up?
   ```bash
   ip link show
   ```

2. **IP address:** Does the interface have the correct IP and prefix?
   ```bash
   ip addr show
   ```

3. **Routing:** Is the default gateway correct?
   ```bash
   ip route
   ```

4. **Gateway:** Can the system reach its router?
   ```bash
   ping -c 4 172.16.1.1
   ```

5. **Internet IP:** Can the system reach an external IP?
   ```bash
   ping -c 4 8.8.8.8
   ```

6. **DNS:** Can the system resolve domain names?
   ```bash
   dig example.com
   ```

7. **Sockets:** Are services listening on the expected ports?
   ```bash
   sudo ss -tulpn
   ```

8. **Logs:** Are there driver or network service errors?
   ```bash
   journalctl -b
   ```

## 10. Important Notes

- `ip` is preferred over `ifconfig` and `route`.
- `ss` is preferred over `netstat`.
- `ip neigh` is preferred over the old `arp` tool.
- `ethtool` helps diagnose Ethernet link and driver issues.
- `dig`, `host` and `getent` help diagnose DNS problems.
- `ip route replace` changes the active default route.
- Runtime IP and route changes may not survive a reboot.
- A successful ping to an IP address does not prove DNS is working.
- A failed ping does not always prove that a host is offline.
- Do not manage the same interface with multiple network managers.

## Useful References

- `man ip`
- `man ip-link`
- `man ip-route`
- `man ss`
- `man nmcli`
- `man ethtool`
