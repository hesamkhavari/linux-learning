# System Event and Historical Monitoring

## 1. Overview

System monitoring helps administrators understand system behavior and investigate problems.

There are three important areas:

- **Real-Time Monitoring:** Checks current CPU, RAM, Disk, and Network usage.
- **Historical Monitoring:** Stores and displays previous performance data.
- **Event Monitoring:** Records system events such as service failures, login activity, and errors.

Historical data helps administrators understand when a problem started and how the system behaved before it happened.

## 2. Monitoring Tools

| Tool | Main Purpose |
|---|---|
| PRTG | Infrastructure and network monitoring |
| Cacti | Network data collection and graphs |
| Zabbix | Infrastructure monitoring, alerts, events, and history |
| collectd | Collects system performance metrics |
| Grafana | Dashboards and data visualization |
| RRDtool | Stores time-series data and creates graphs |

### Important Differences

- **PRTG:** A commercial monitoring platform.
- **Cacti:** Mainly used for network monitoring and graphing, often with SNMP.
- **Zabbix:** Monitors servers, networks, services, metrics, and events.
- **collectd:** A lightweight daemon that collects system statistics using plugins.
- **Grafana:** Displays data from supported data sources in dashboards.
- **RRDtool:** Stores time-series data in Round Robin Database files and generates graphs.

## 3. collectd – System Statistics Collection

`collectd` is a daemon that collects system performance data.

It uses plugins to monitor different system resources.

### Install collectd

```bash
sudo apt update
sudo apt install collectd
```

### Check Service Status

```bash
sudo systemctl status collectd
sudo systemctl enable --now collectd
sudo systemctl restart collectd
```

### Configuration File

```bash
sudo nano /etc/collectd/collectd.conf
```

### Common Plugins

```conf
LoadPlugin cpu
LoadPlugin memory
LoadPlugin df
LoadPlugin disk
LoadPlugin interface
LoadPlugin processes
LoadPlugin uptime
LoadPlugin battery
LoadPlugin cpufreq
```

Plugin purposes:

- `cpu`: CPU usage.
- `memory`: RAM usage.
- `df`: Filesystem usage.
- `disk`: Disk I/O statistics.
- `interface`: Network interface statistics.
- `processes`: Process statistics.
- `uptime`: System uptime.
- `battery`: Battery information.
- `cpufreq`: CPU frequency.

### Configure Collection Interval

```conf
Interval 10
```

Collect statistics every 10 seconds.

### Test Configuration

```bash
sudo collectd -t
```

### Restart and Check Logs

```bash
sudo systemctl restart collectd
sudo journalctl -u collectd -n 50
```

## 4. Data Storage and Graphs

collectd collects metrics, but it also needs an output destination to store or send them.

Common options:

- RRDtool
- Graphite
- InfluxDB

### RRDtool

RRDtool stores time-series data and supports graph generation.

Enable its plugin if it is available in your collectd installation:

```conf
LoadPlugin rrdtool

<Plugin rrdtool>
    DataDir "/var/lib/collectd/rrd"
</Plugin>
```

Restart collectd:

```bash
sudo systemctl restart collectd
```

Check whether RRD files are being created:

```bash
sudo find /var/lib/collectd/rrd -type f
```

The exact storage path depends on the configuration and distribution.

### Important RRDtool Concepts

- **Data Source (DS):** Defines the type of data stored.
- **RRA:** Stores summarized data over time.
- **Graph:** Displays collected data visually.
- **DataSet:** Defines data types and their properties in collectd.
- **FLUSH:** A command used in some RRD caching workflows to write pending updates.

## 5. Historical System Events – journalctl

System logs are important for investigating previous events.

### View System Logs

```bash
journalctl
journalctl -b
journalctl -b -1
journalctl -n 50
journalctl -f
```

- `-b`: Current boot logs.
- `-b -1`: Previous boot logs.
- `-n 50`: Last 50 entries.
- `-f`: Follow new log entries.

### Filter by Service

```bash
journalctl -u ssh
journalctl -u collectd
```

### Filter by Time

```bash
journalctl --since "1 hour ago"
journalctl --since today
journalctl --since "2026-12-17 10:00:00"
```

### Show Errors

```bash
journalctl -p err
journalctl -p warning
```

### Kernel Messages

```bash
dmesg -T
```

Useful for investigating hardware and kernel-related events.

## 6. Other Useful Log Commands

```bash
last
lastb
who
uptime
```

- `last`: Shows previous login sessions.
- `lastb`: Shows recorded failed login attempts (requires appropriate permissions and accounting support).
- `who`: Shows currently logged-in users.
- `uptime`: Shows system uptime and load average.

## 7. Important Monitoring Concepts

- **Metric:** A numerical measurement, such as CPU usage.
- **Event:** A recorded occurrence, such as a service failure.
- **Log:** A record containing information about system activity.
- **History:** Previously collected data.
- **Trend:** A long-term pattern in collected data.
- **Alert:** A notification about a specific condition.
- **Dashboard:** A visual overview of monitoring information.

## 8. Basic Troubleshooting Workflow

1. Check the current system status.
2. Review historical metrics.
3. Check system logs with `journalctl`.
4. Identify when the problem started.
5. Check related service logs.
6. Compare system metrics before and after the event.
7. Identify the possible cause and document the result.

## 9. Quick Command Reference

| Purpose | Command |
|---|---|
| Install collectd | `sudo apt install collectd` |
| Check collectd | `systemctl status collectd` |
| Edit configuration | `sudo nano /etc/collectd/collectd.conf` |
| Test configuration | `sudo collectd -t` |
| Restart service | `sudo systemctl restart collectd` |
| Check collectd logs | `journalctl -u collectd` |
| View current boot logs | `journalctl -b` |
| View previous boot logs | `journalctl -b -1` |
| Follow live logs | `journalctl -f` |
| Show errors | `journalctl -p err` |
| Show kernel messages | `dmesg -T` |
| Show login history | `last` |

## Important Notes

- collectd mainly collects performance metrics; it is not a complete log management system.
- Use `journalctl` to investigate systemd journal events.
- Historical monitoring requires data collection and storage to be configured.
- RRDtool is one possible storage and graphing option.
- Monitoring and backups are both important parts of system administration.
