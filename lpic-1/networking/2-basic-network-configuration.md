# Basic Network Configuration in Linux

## 1. Hostname Configuration

A **Hostname** is the name assigned to a computer on a network.

View the current hostname:

```bash
hostname
hostnamectl
```

Set a temporary hostname:

```bash
sudo hostname computer.hesam
```

Set a permanent hostname:

```bash
sudo hostnamectl set-hostname computer.hesam
```

The persistent hostname is commonly stored in:

```text
/etc/hostname
```

Edit it manually:

```bash
sudo nano /etc/hostname
```

**Important:**
- `hostname`: Displays or temporarily changes the current hostname.
- `hostnamectl`: Manages the system hostname and is preferred on modern systemd-based Linux systems.

## 2. The `/etc/hosts` File

The `/etc/hosts` file provides local hostname-to-IP mappings.

Example:

```text
127.0.0.1       localhost
127.0.1.1       computer.hesam
192.168.1.10    server01
192.168.1.20    client01
```

Test name resolution:

```bash
ping computer.hesam
getent hosts server01
```

**Important:**
- `/etc/hosts` is a local name-resolution source.
- It does not configure DNS for the whole network.
- Debian systems commonly use `127.0.1.1` for the machine's hostname.

## 3. Name Resolution and `/etc/nsswitch.conf`

Linux can use different sources to resolve hostnames.

The configuration file is:

```text
/etc/nsswitch.conf
```

Example:

```text
hosts: files mdns4_minimal [NOTFOUND=return] dns
```

Common sources:

| Source | Purpose |
|---|---|
| `files` | Uses `/etc/hosts` |
| `dns` | Uses DNS servers |
| `mdns` | Uses multicast DNS |

The order determines which sources are checked and when.

For example:

```text
hosts: files dns
```

Linux checks `/etc/hosts` first, then DNS.

## 4. DNS Client Configuration

DNS translates domain names into IP addresses.

The traditional resolver configuration file is:

```text
/etc/resolv.conf
```

Example:

```text
nameserver 8.8.8.8
nameserver 1.1.1.1
```

Check DNS configuration:

```bash
cat /etc/resolv.conf
```

Test DNS:

```bash
dig example.com
getent hosts example.com
```

**Important:** On modern systems, `/etc/resolv.conf` may be generated or managed by NetworkManager, systemd-resolved, or another network service. Manual changes may be overwritten.

For systemd-resolved:

```bash
resolvectl status
resolvectl query example.com
```

## 5. Network Configuration in Debian

Debian can use different network management tools.

Common methods:

- `ifupdown`: Traditional configuration using `/etc/network/interfaces`.
- `NetworkManager`: Common on desktop systems and also usable on servers.
- `systemd-networkd`: Another systemd-based network manager.

Do not configure the same interface independently with multiple network managers.

### Traditional Configuration: ifupdown

Configuration file:

```text
/etc/network/interfaces
```

Install ifupdown if required:

```bash
sudo apt install ifupdown
```

Example: Static IPv4 configuration:

```text
auto enp0s3
iface enp0s3 inet static
    address 172.16.1.250
    netmask 255.255.0.0
    gateway 172.16.1.1
    dns-nameservers 8.8.8.8 1.1.1.1
```

Example: DHCP configuration:

```text
auto enp0s3
iface enp0s3 inet dhcp
```

Important options:

| Option | Purpose |
|---|---|
| `auto` | Start the interface during boot |
| `iface` | Define interface configuration |
| `inet` | Use IPv4 |
| `static` | Configure a static address |
| `dhcp` | Obtain configuration from DHCP |
| `address` | IP address |
| `netmask` | Subnet mask |
| `gateway` | Default gateway |
| `dns-nameservers` | DNS server addresses |

Apply changes:

```bash
sudo ifdown enp0s3
sudo ifup enp0s3
```

Or restart the networking service:

```bash
sudo systemctl restart networking
```

Check status:

```bash
ip addr
ip route
```

**Note:** The `dns-nameservers` option is commonly used with the `resolvconf` integration. It is not automatically supported by every resolver setup.

## 6. NetworkManager in Debian and Modern Linux

NetworkManager is a common tool for managing network connections.

Check its status:

```bash
systemctl status NetworkManager
```

Install on Debian if needed:

```bash
sudo apt install network-manager
```

Show network devices:

```bash
nmcli device status
```

Show connection profiles:

```bash
nmcli connection show
```

Show active connections:

```bash
nmcli connection show --active
```

### Configure a Static IP with nmcli

First, find the connection name:

```bash
nmcli connection show
```

Example: Configure a connection named `Wired connection 1`:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.method manual \
  ipv4.addresses 172.16.1.250/16 \
  ipv4.gateway 172.16.1.1 \
  ipv4.dns "8.8.8.8 1.1.1.1"
```

Activate the connection:

```bash
sudo nmcli connection up "Wired connection 1"
```

Configure DHCP:

```bash
sudo nmcli connection modify "Wired connection 1" ipv4.method auto
sudo nmcli connection up "Wired connection 1"
```

**Important:** NetworkManager connection profiles are commonly stored in:

```text
/etc/NetworkManager/system-connections/
```

On Debian, interfaces listed in `/etc/network/interfaces` may not be managed by NetworkManager, depending on its configuration.

## 7. Network Configuration in Red Hat-Based Systems

Older Red Hat systems used configuration files under:

```text
/etc/sysconfig/network-scripts/
```

Example legacy configuration:

```text
/etc/sysconfig/network-scripts/ifcfg-eth0
```

Example:

```ini
DEVICE=eth0
TYPE=Ethernet
BOOTPROTO=none
ONBOOT=yes
IPADDR=172.16.1.102
PREFIX=16
GATEWAY=172.16.1.1
DNS1=8.8.8.8
DNS2=1.1.1.1
```

Common options:

| Option | Purpose |
|---|---|
| `DEVICE` | Network interface name |
| `TYPE` | Interface type |
| `BOOTPROTO=none` | Static configuration |
| `BOOTPROTO=dhcp` | DHCP configuration |
| `ONBOOT=yes` | Start during boot |
| `IPADDR` | IP address |
| `PREFIX` | Network prefix length |
| `NETMASK` | Subnet mask |
| `GATEWAY` | Default gateway |
| `DNS1`, `DNS2` | DNS servers |

Older systems may also use:

```text
/etc/sysconfig/network
```

Example:

```ini
NETWORKING=yes
HOSTNAME=computer.hesam
```

**Modern Note:** RHEL 9 uses NetworkManager keyfiles by default. The old `ifcfg` format is deprecated. Do not rely on `/etc/sysconfig/network-scripts/` for new configurations.

## 8. NetworkManager in Red Hat-Based Systems

Modern Red Hat-based systems use NetworkManager.

Check service status:

```bash
systemctl status NetworkManager
```

List devices and connections:

```bash
nmcli device status
nmcli connection show
```

Configure a static IP:

```bash
sudo nmcli connection modify "System eth0" \
  ipv4.method manual \
  ipv4.addresses 172.16.1.102/16 \
  ipv4.gateway 172.16.1.1 \
  ipv4.dns "8.8.8.8 1.1.1.1"
```

Activate the connection:

```bash
sudo nmcli connection up "System eth0"
```

Switch to DHCP:

```bash
sudo nmcli connection modify "System eth0" ipv4.method auto
sudo nmcli connection up "System eth0"
```

The connection name is only an example. Use the actual name shown by `nmcli connection show`.

## 9. Temporary Network Configuration

The `ip` command changes the current network state without permanently saving the configuration.

Display interfaces:

```bash
ip addr
ip link
```

Enable or disable an interface:

```bash
sudo ip link set enp0s3 up
sudo ip link set enp0s3 down
```

Assign an IP address:

```bash
sudo ip addr add 172.16.1.160/24 dev enp0s3
```

Remove an IP address:

```bash
sudo ip addr del 172.16.1.160/24 dev enp0s3
```

Add a default route:

```bash
sudo ip route add default via 172.16.1.1
```

Delete a default route:

```bash
sudo ip route del default via 172.16.1.1
```

Check the routing table:

```bash
ip route
```

These changes are normally lost after reboot or when another network manager reconfigures the interface.

## 10. Legacy Temporary Commands

Older Linux systems commonly use `ifconfig` and `route`.

Display interface configuration:

```bash
ifconfig
ifconfig eth0
```

Enable or disable an interface:

```bash
sudo ifconfig eth0 up
sudo ifconfig eth0 down
```

Set an IP address:

```bash
sudo ifconfig eth0 172.16.1.160
```

Set a subnet mask:

```bash
sudo ifconfig eth0 netmask 255.255.255.0
```

Display routes:

```bash
route
route -n
```

Add a default route:

```bash
sudo route add default gw 172.16.1.1
```

Remove a default route:

```bash
sudo route del default gw 172.16.1.1
```

These commands are provided by the legacy `net-tools` package. Prefer `ip` and `ip route` on modern systems.

## 11. MAC Address Configuration

A MAC address identifies a network interface at the link layer.

View MAC addresses:

```bash
ip link show
```

Temporary MAC address change using modern tools:

```bash
sudo ip link set dev eth0 down
sudo ip link set dev eth0 address 02:11:22:33:44:55
sudo ip link set dev eth0 up
```

Legacy syntax:

```bash
sudo ifconfig eth0 hw ether 02:11:22:33:44:55
```

The change is normally temporary and may be overwritten by NetworkManager or after reboot.

**Important:** Changing a MAC address can interrupt network connectivity and may affect network access policies.

## 12. Useful Network Management Commands

| Command | Purpose |
|---|---|
| `hostnamectl` | Manage hostname |
| `ip addr` | Display IP addresses |
| `ip link` | Display network interfaces |
| `ip route` | Display routing table |
| `ip neigh` | Display neighbor table |
| `nmcli` | Manage NetworkManager |
| `resolvectl` | Manage and inspect systemd-resolved |
| `ping` | Test network reachability |
| `getent hosts` | Test system hostname resolution |
| `dig` | Query DNS |
| `ss -tuln` | Display listening sockets |
| `ethtool` | Display and manage Ethernet device settings |

Install ethtool:

```bash
sudo apt install ethtool
sudo dnf install ethtool
```

Check interface link information:

```bash
sudo ethtool eth0
```

## 13. Basic Network Troubleshooting

Follow this order when troubleshooting:

### Step 1: Check the Hostname

```bash
hostnamectl
```

### Step 2: Check Network Interfaces

```bash
ip -br addr
ip link
```

### Step 3: Check the Routing Table

```bash
ip route
```

### Step 4: Check DNS

```bash
cat /etc/resolv.conf
resolvectl status
```

### Step 5: Test Connectivity

```bash
ping -c 4 172.16.1.1
ping -c 4 8.8.8.8
ping -c 4 example.com
```

### Step 6: Check Network Services

```bash
systemctl status NetworkManager
systemctl status networking
```

Only one of these services may be responsible for managing the interface, depending on the system.

### Common Problems

| Problem | Possible Cause |
|---|---|
| No IP address | DHCP or interface problem |
| Cannot reach gateway | Incorrect IP, subnet or local network issue |
| External IP unreachable | Routing or firewall problem |
| IP works but domain fails | DNS problem |
| Configuration disappears after reboot | Only temporary configuration was applied |
| Interface is unmanaged | Conflicting network managers or configuration |

## Important Notes

- `/etc/hostname` stores the persistent hostname on many Linux systems.
- `/etc/hosts` provides local hostname mappings.
- `/etc/nsswitch.conf` controls the order of name-resolution sources.
- `/etc/resolv.conf` contains resolver configuration, but may be automatically managed.
- Debian can use ifupdown, NetworkManager or systemd-networkd.
- Modern Red Hat systems use NetworkManager.
- `nmcli` manages persistent NetworkManager connection profiles.
- `ip` is preferred over legacy `ifconfig`.
- `ip route` is preferred over legacy `route`.
- Temporary IP and route changes are not normally persistent.
- Avoid configuring the same interface with multiple network managers.
