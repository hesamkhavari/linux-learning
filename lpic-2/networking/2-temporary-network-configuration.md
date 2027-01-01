# Temporary Network Configuration in Linux

## 1. Overview

Linux provides tools to configure network interfaces temporarily.

These settings are usually lost after reboot or may be overwritten by NetworkManager or another network service.

Main tools:

| Tool | Purpose |
|---|---|
| `ip` | Modern network interface and routing management. |
| `ifconfig` | Legacy interface configuration tool. |
| `ip route` | Manage routing tables. |
| `iw` | Manage and inspect wireless devices. |
| `iwconfig` | Legacy wireless configuration tool. |
| `nmcli` | Manage NetworkManager connections. |
| `ping` | Test network connectivity. |

## 2. Identify Network Interfaces

Display network interfaces:

```bash
ip link
ip addr
```

Display all interfaces, including inactive ones:

```bash
ip link show
```

Legacy commands:

```bash
ifconfig
ifconfig -a
```

Example interface names:

```text
ens33   Ethernet
wlan0   Wireless
```

Modern Linux systems may use names such as `enp0s3` and `wlp2s0`.

## 3. Temporary Ethernet Configuration

Assume the interface is `ens33`.

### Enable the interface

```bash
sudo ip link set ens33 up
```

Legacy:

```bash
sudo ifconfig ens33 up
```

### Configure an IPv4 address

```bash
sudo ip addr add 192.168.1.222/24 dev ens33
```

Legacy:

```bash
sudo ifconfig ens33 192.168.1.222 netmask 255.255.255.0
```

### Display the IP address

```bash
ip addr show dev ens33
```

### Remove an IP address

```bash
sudo ip addr del 192.168.1.222/24 dev ens33
```

### Disable the interface

```bash
sudo ip link set ens33 down
```

Enable it again:

```bash
sudo ip link set ens33 up
```

## 4. Configure Default Gateway

Display the routing table:

```bash
ip route
```

Add a default gateway:

```bash
sudo ip route add default via 192.168.1.1 dev ens33
```

Display routes:

```bash
ip route show
```

Delete the default route:

```bash
sudo ip route del default via 192.168.1.1 dev ens33
```

Legacy commands:

```bash
route
sudo route add default gw 192.168.1.1 ens33
sudo route del default gw 192.168.1.1 ens33
```

## 5. DNS Configuration

DNS is required to resolve domain names.

Check DNS configuration:

```bash
cat /etc/resolv.conf
```

Test DNS resolution:

```bash
getent hosts example.com
```

Temporary DNS configuration may be managed through `/etc/resolv.conf`, but NetworkManager or `systemd-resolved` may overwrite it.

## 6. Network Connectivity Testing

### Test local network connectivity

```bash
ping 192.168.1.1
```

### Test Internet connectivity using an IP address

```bash
ping 8.8.8.8
```

### Test DNS resolution and connectivity

```bash
ping example.com
```

### Stop ping

Press:

```text
Ctrl + C
```

**Troubleshooting order:**

1. Check interface status.
2. Check IP address and subnet.
3. Check default gateway.
4. Test local network connectivity.
5. Test external IP connectivity.
6. Check DNS resolution.

## 7. Wireless Interface Configuration

### Identify wireless interfaces

```bash
ip link
iw dev
```

Legacy:

```bash
iwconfig
iwconfig -a
```

### Enable a wireless interface

```bash
sudo ip link set wlan0 up
```

Legacy:

```bash
sudo ifconfig wlan0 up
```

### Scan for wireless networks

```bash
sudo iw dev wlan0 scan
```

Display network names:

```bash
sudo iw dev wlan0 scan | grep SSID
```

Legacy:

```bash
sudo iwlist wlan0 scan
```

## 8. Connect to a Wi-Fi Network

`iw` can inspect and configure wireless interfaces, but it does not handle WPA/WPA2 authentication by itself.

For normal Wi-Fi connections, NetworkManager is usually the easiest option.

### Using nmcli

List available networks:

```bash
nmcli device wifi list
```

Connect to an open network:

```bash
sudo nmcli device wifi connect "NetworkName" ifname wlan0
```

Connect to a password-protected network:

```bash
sudo nmcli device wifi connect "NetworkName" password "WiFiPassword" ifname wlan0
```

Check connection status:

```bash
nmcli device status
nmcli connection show --active
```

**Security note:** Avoid placing real passwords directly in shell history. Use an appropriate secure authentication method for your environment.

### Using wpa_supplicant

`wpa_supplicant` can manage WPA/WPA2 authentication.

Example configuration:

```text
network={
    ssid="NetworkName"
    psk="WiFiPassword"
}
```

A configuration file can be used with:

```bash
sudo wpa_supplicant -B -i wlan0 -c /etc/wpa_supplicant/wpa_supplicant.conf
```

Request an IPv4 address:

```bash
sudo dhclient wlan0
```

Check the result:

```bash
ip addr show wlan0
ip route
```

## 9. DHCP Configuration

DHCP automatically provides network settings such as IP address, subnet mask, gateway, and DNS.

Request an address using the legacy DHCP client:

```bash
sudo dhclient -v ens33
```

Release the DHCP lease:

```bash
sudo dhclient -r ens33
```

Request a new lease:

```bash
sudo dhclient ens33
```

**Note:** `dhclient` may not be installed on systems where NetworkManager or another DHCP client manages the interface.

## 10. Useful Wireless Commands

| Command | Purpose |
|---|---|
| `iw dev` | Show wireless devices. |
| `iw dev wlan0 link` | Show current wireless connection. |
| `iw dev wlan0 scan` | Scan available networks. |
| `iw list` | Display wireless hardware capabilities. |
| `rfkill list` | Check wireless radio blocks. |
| `rfkill unblock wifi` | Unblock Wi-Fi radio. |
| `nmcli device wifi list` | List available Wi-Fi networks. |
| `nmcli device status` | Display NetworkManager device status. |

## 11. Useful Network Troubleshooting Commands

```bash
ip link
ip addr
ip route
ip neigh
ss -tulnp
ping -c 4 8.8.8.8
traceroute 8.8.8.8
```

| Command | Purpose |
|---|---|
| `ip neigh` | Display ARP and neighbor information. |
| `ss -tulnp` | Display listening sockets. |
| `traceroute` | Show the network path to a destination. |
| `ethtool ens33` | Display Ethernet link information. |
| `journalctl -u NetworkManager` | Check NetworkManager logs. |

## 12. Important Notes

- `ip` and `iw` are modern tools; `ifconfig`, `route`, and `iwconfig` are legacy tools.
- `ip` commands usually change runtime settings, not persistent network profiles.
- NetworkManager may overwrite manually configured settings.
- Ethernet and Wi-Fi interfaces need an IP configuration to communicate at Layer 3.
- A default gateway is normally required to reach networks outside the local subnet.
- DNS is not required to communicate directly with an IP address.
- A successful ping to an IP address does not prove that DNS is working.

**Remember:** Interface → IP Address → Gateway → DNS → Connectivity Test.
