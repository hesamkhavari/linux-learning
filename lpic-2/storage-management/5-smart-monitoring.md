# S.M.A.R.T. Disk Health Monitoring

## 1. What Is S.M.A.R.T.?

S.M.A.R.T. stands for **Self-Monitoring, Analysis and Reporting Technology**.

It is a monitoring technology built into many HDDs, SSDs and NVMe drives.

- Monitors disk health and operating conditions.
- Records errors and disk-related statistics.
- Reports possible hardware problems.
- Helps detect early signs of disk failure.

**Important:**
- SMART does not guarantee failure prediction.
- SMART is available on many physical drives, but not every storage device supports it.
- Virtual machines may not expose physical disk SMART data unless disk passthrough is configured.
- A `PASSED` result does not guarantee that a disk is completely healthy.
- SMART monitoring does not replace regular backups.

## 2. Install smartmontools

`smartmontools` provides two main tools:

- `smartctl`: Reads SMART information and runs disk self-tests.
- `smartd`: Monitors disks automatically in the background.

Debian / Ubuntu:

```bash
sudo apt update
sudo apt install smartmontools
```

RHEL / Fedora:

```bash
sudo dnf install smartmontools
```

## 3. Identify Storage Devices

List disks and partitions:

```bash
lsblk -o NAME,MODEL,SIZE,TYPE
sudo fdisk -l
```

Scan for SMART-compatible devices:

```bash
sudo smartctl --scan
sudo smartctl --scan-open
```

## 4. Check SMART Status

Display device information:

```bash
sudo smartctl -i /dev/sda
```

Check overall health:

```bash
sudo smartctl -H /dev/sda
```

Display SMART attributes:

```bash
sudo smartctl -A /dev/sda
```

Display general SMART information:

```bash
sudo smartctl -a /dev/sda
```

Display extended information:

```bash
sudo smartctl -x /dev/sda
```

Important options:

| Option | Description |
|---|---|
| `-i` | Device information |
| `-H` | Overall health status |
| `-A` | SMART attributes |
| `-a` | General SMART information |
| `-x` | Extended SMART information |
| `-c` | Device capabilities and test information |

## 5. SMART Self-Tests

SMART supports different types of self-tests.

**Short Test:**

```bash
sudo smartctl -t short /dev/sda
```

**Extended / Long Test:**

```bash
sudo smartctl -t long /dev/sda
```

Check test capabilities and estimated duration:

```bash
sudo smartctl -c /dev/sda
```

Display test results:

```bash
sudo smartctl -l selftest /dev/sda
```

Display the disk error log:

```bash
sudo smartctl -l error /dev/sda
```

- Short test: Performs a basic diagnostic test.
- Long test: Performs a more extensive examination and may take a long time.

Tests generally do not modify user data, but schedule them appropriately on production systems.

## 6. Important SMART Attributes

Some common HDD and SSD attributes:

| Attribute | Description |
|---|---|
| Reallocated_Sector_Ct | Number of sectors replaced due to errors |
| Current_Pending_Sector | Sectors waiting for reallocation |
| Offline_Uncorrectable | Uncorrectable errors found during offline scanning |
| Power_On_Hours | Total operating time |
| Power_Cycle_Count | Number of power cycles |
| Temperature_Celsius | Drive temperature |
| UDMA_CRC_Error_Count | Interface transmission errors |
| Wear_Leveling_Count | SSD wear-related information |

**Important:** Attribute IDs, names and raw values can differ between manufacturers and device types. Do not interpret every attribute using one universal rule.

## 7. Enable SMART Monitoring

SMART can usually be enabled if the device supports it:

```bash
sudo smartctl -s on /dev/sda
```

Verify:

```bash
sudo smartctl -i /dev/sda
```

## 8. Automatic Monitoring with smartd

`smartd` monitors storage devices in the background and records warnings and SMART changes.

Check the service:

```bash
systemctl status smartd
```

Depending on the distribution, the service may be named `smartmontools`.

Find available service names:

```bash
systemctl list-unit-files | grep -E 'smartd|smartmontools'
```

Start and enable the appropriate service:

```bash
sudo systemctl enable --now smartd
```

On Debian / Ubuntu, the following configuration may also be used:

```bash
sudo nano /etc/default/smartmontools
```

Set:

```text
start_smartd=yes
```

Then start the service using the service name provided by the distribution.

## 9. Configure smartd

Main configuration file:

```bash
sudo nano /etc/smartd.conf
```

A common configuration for scanning supported devices:

```text
DEVICESCAN -a
```

This allows smartd to scan devices and monitor their SMART information.

Check logs:

```bash
sudo journalctl -u smartd
sudo journalctl -u smartmontools
```

The available service name and log configuration depend on the distribution.

## 10. Troubleshooting

SMART is not available:

- Check whether the drive supports SMART.
- Check whether SMART is enabled.
- Check device permissions.
- Check USB-to-SATA bridge support.
- Check RAID controller and storage passthrough configuration.

Useful commands:

```bash
sudo smartctl --scan-open
sudo smartctl -i /dev/sda
sudo smartctl -x /dev/sda
sudo journalctl -u smartd
```

**Important health notes:**

- `PASSED` does not mean that failure is impossible.
- Increasing pending or reallocated sectors should be investigated.
- Uncorrectable errors require attention.
- Unexpected temperature or error changes should be investigated.
- If a drive shows signs of failure, prioritize backup and replacement planning.

## Quick Reference

| Command | Description |
|---|---|
| `smartctl --scan` | Find storage devices |
| `smartctl -i DEVICE` | Show device information |
| `smartctl -H DEVICE` | Check overall health |
| `smartctl -A DEVICE` | Show SMART attributes |
| `smartctl -a DEVICE` | Show SMART information |
| `smartctl -x DEVICE` | Show extended information |
| `smartctl -t short DEVICE` | Run short self-test |
| `smartctl -t long DEVICE` | Run extended self-test |
| `smartctl -l selftest DEVICE` | Show self-test results |
| `smartctl -l error DEVICE` | Show device error log |
| `systemctl status smartd` | Check monitoring service |

## Important Notes

- SMART is supported by many HDD, SSD and NVMe devices.
- `smartctl` is used for manual inspection and testing.
- `smartd` provides background monitoring.
- SMART does not guarantee early detection of every disk failure.
- Always keep regular backups of important data.
- For NVMe devices, use the device path reported by `smartctl --scan`; the available health information differs from SATA devices.
