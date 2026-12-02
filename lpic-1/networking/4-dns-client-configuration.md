# DNS Client Configuration and Troubleshooting

## 1. DNS Basics

DNS (Domain Name System) translates domain names into IP addresses.

Example:

```text
google.com → IP address
```

When a user runs `ping google.com`, Linux must resolve the hostname before sending packets.

### Basic Troubleshooting

```bash
ping -c 4 8.8.8.8
ping -c 4 google.com
```

- IP ping works, hostname ping fails: DNS or name-resolution problem is likely.
- Both fail: Check routing, gateway, firewall and network connectivity.

---

## 2. Name Resolution Configuration

Linux uses several sources to resolve hostnames.

### /etc/nsswitch.conf

Controls the order of name resolution sources.

```bash
sudo nano /etc/nsswitch.conf
```

Example:

```text
hosts: files dns
```

- `files`: Check `/etc/hosts`.
- `dns`: Query DNS servers.

The order matters. `files dns` checks local hosts entries before DNS.

Inspect the configuration:

```bash
grep '^hosts:' /etc/nsswitch.conf
```

### /etc/hosts

Contains static hostname-to-IP mappings.

```bash
sudo nano /etc/hosts
```

Example:

```text
127.0.0.1       localhost
192.168.1.110   server1.local server1
```

Test:

```bash
getent hosts server1
ping -c 4 server1
```

Local entries can override DNS results when `files` is checked first.

---

## 3. DNS Client Configuration: /etc/resolv.conf

This file contains DNS resolver settings.

```bash
sudo nano /etc/resolv.conf
```

Example:

```text
nameserver 172.16.1.1
nameserver 8.8.8.8
nameserver 4.2.2.4
```

- `nameserver`: DNS server IP address.
- Multiple servers can be configured.
- The file can also contain `search` and `options` settings.

Example:

```text
search example.local
options timeout:2 attempts:2
```

### Important

- `/etc/resolv.conf` may be generated or managed by NetworkManager, DHCP or systemd-resolved.
- Manual changes may be overwritten.
- Check whether it is a symbolic link:

```bash
ls -l /etc/resolv.conf
cat /etc/resolv.conf
```

---

## 4. Modern DNS Management

### systemd-resolved

Check DNS configuration:

```bash
resolvectl status
resolvectl dns
resolvectl domain
```

Query a hostname:

```bash
resolvectl query google.com
```

Flush DNS cache:

```bash
sudo resolvectl flush-caches
```

Set DNS servers for an interface temporarily:

```bash
sudo resolvectl dns eth0 8.8.8.8 4.2.2.4
```

### NetworkManager

View active connections:

```bash
nmcli connection show --active
```

Set DNS servers on a connection:

```bash
sudo nmcli connection modify "Wired connection 1" ipv4.dns "8.8.8.8 4.2.2.4"
```

Prevent automatic DNS settings from DHCP from being used:

```bash
sudo nmcli connection modify "Wired connection 1" ipv4.ignore-auto-dns yes
```

Reactivate the connection:

```bash
sudo nmcli connection up "Wired connection 1"
```

Verify:

```bash
nmcli device show
resolvectl status
```

Use the actual connection name and interface name on your system.

---

## 5. DNS Troubleshooting Tools

### host

Performs simple DNS lookups.

```bash
host google.com
host 8.8.8.8
host -t MX google.com
```

### dig

Provides detailed DNS query information.

```bash
dig google.com
dig google.com A
dig google.com AAAA
dig google.com MX
dig google.com NS
dig @8.8.8.8 google.com
```

Common record types:

- `A`: IPv4 address
- `AAAA`: IPv6 address
- `MX`: Mail servers
- `NS`: Name servers
- `CNAME`: Canonical name
- `TXT`: Text records
- `PTR`: Reverse DNS

Useful options:

```bash
dig +short google.com
dig +trace google.com
dig -x 8.8.8.8
```

### getent

Tests name resolution through the system's configured name service.

```bash
getent hosts google.com
getent ahosts google.com
```

This is useful because `dig` queries DNS directly, while `getent` follows the system name-resolution configuration.

---

## 6. Practical Scenario: DNS Troubleshooting

### Problem

```bash
ping -c 4 8.8.8.8
```

Works.

```bash
ping -c 4 google.com
```

Fails.

### Step 1: Check Routing

```bash
ip route
ip route get 8.8.8.8
```

### Step 2: Check DNS Configuration

```bash
cat /etc/resolv.conf
grep '^hosts:' /etc/nsswitch.conf
```

### Step 3: Check Local Host Entries

```bash
getent hosts google.com
```

### Step 4: Test a Specific DNS Server

```bash
dig @8.8.8.8 google.com
```

### Step 5: Check DNS Service

```bash
resolvectl status
```

### Step 6: Test Again

```bash
getent hosts google.com
ping -c 4 google.com
```

If the direct DNS query works but normal hostname resolution fails, investigate NSS configuration, the local resolver service and `/etc/resolv.conf`.

---

## 7. Important Notes

- DNS normally uses UDP port 53 and can also use TCP port 53.
- `dig @8.8.8.8` queries a specific DNS server.
- `getent` tests the system's normal name-resolution path.
- `/etc/hosts` provides local static name mappings.
- `/etc/nsswitch.conf` controls name-resolution order.
- `/etc/resolv.conf` provides resolver settings for traditional DNS clients.
- `systemd-resolved` may provide local DNS caching and a stub resolver.
- DNS server configuration should be managed through the active network manager.
- A successful IP ping does not guarantee that DNS is working.

## Useful References

```bash
man hosts
man nsswitch.conf
man resolv.conf
man dig
man host
man resolvectl
man systemd-resolved
```
