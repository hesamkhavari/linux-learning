# Disk Tuning and Performance Management

## 1. Overview

Linux provides different tools to inspect and tune storage devices.

| Tool | Purpose |
|---|---|
| `hdparm` | Inspect and configure ATA/SATA device parameters. |
| `sdparm` | Inspect and configure SCSI device parameters. |
| `tune2fs` | Manage EXT2/EXT3/EXT4 filesystem parameters. |
| `sysctl` | View and change Linux kernel parameters. |
| `iostat` | Monitor disk I/O performance. |
| `fio` | Test storage performance with configurable workloads. |

**Important:** These tools work at different levels. Disk tuning, filesystem tuning, and kernel tuning are not the same thing.

## 2. Install Tools

### Debian / Ubuntu

```bash
sudo apt update
sudo apt install hdparm sdparm sysstat fio
```

### RHEL-based systems

```bash
sudo dnf install hdparm sdparm sysstat fio
```

## 3. HDPARM

`hdparm` is used to inspect and configure supported ATA/SATA device parameters.

### Identify a disk

```bash
sudo hdparm -I /dev/sda
```

Displays device information and supported features.

### Check power status

```bash
sudo hdparm -C /dev/sda
```

### Read performance test

```bash
sudo hdparm -t /dev/sda
```

Measures device read performance.

### Cached read test

```bash
sudo hdparm -T /dev/sda
```

Measures cached reads. This is not a physical disk speed test.

### Display current settings

```bash
sudo hdparm /dev/sda
```

**Important options:**

| Option | Description |
|---|---|
| `-I` | Display detailed device information. |
| `-i` | Display device identification information. |
| `-C` | Check device power state. |
| `-t` | Test buffered disk reads. |
| `-T` | Test cached reads. |
| `-S` | Configure the standby timeout on supported devices. |

**Power management example:**

```bash
sudo hdparm -S 24 /dev/sda
```

On supported devices, `24` represents approximately 2 minutes before standby.

Be careful: frequent spin-down and spin-up cycles may increase mechanical wear. Modern systems often manage power settings automatically.

**DMA note:** `hdparm -d1` is an older DMA configuration command. Do not force DMA settings on modern systems without checking hardware and driver support.

## 4. SDPARM

`sdparm` manages supported SCSI device parameters.

It is commonly useful with:
- SAS disks
- SCSI devices
- Some USB storage devices

### Display device parameters

```bash
sudo sdparm /dev/sda
```

### Display device identification

```bash
sudo sdparm --inquiry /dev/sda
```

### Display caching parameters

```bash
sudo sdparm --page=ca /dev/sda
```

### Read Write Cache status

```bash
sudo sdparm --get=WCE /dev/sda
```

`WCE` means Write Cache Enable.

**Important:** Available parameters depend on the device and its firmware. Do not change write-cache settings without understanding their effect on data safety.

## 5. TUNE2FS

`tune2fs` manages filesystem parameters for EXT2, EXT3, and EXT4.

It does not tune the physical disk.

### Display filesystem information

```bash
sudo tune2fs -l /dev/sda1
```

### Configure reserved blocks percentage

```bash
sudo tune2fs -m 5 /dev/sda1
```

Sets the reserved block percentage to 5%.

### Configure filesystem check interval

```bash
sudo tune2fs -i 30d /dev/sda1
```

Sets the time interval for filesystem checks.

### Configure maximum mount count

```bash
sudo tune2fs -c 30 /dev/sda1
```

Sets the maximum mount count before a filesystem check is triggered.

**Sparse Superblocks:**

Sparse Superblocks reduce the number of backup superblocks stored in an EXT filesystem.

Older versions of `tune2fs` support:

```bash
sudo tune2fs -s 1 /dev/sda1
```

On newer versions, the corresponding feature option is:

```bash
sudo tune2fs -O sparse_super /dev/sda1
```

This is a filesystem feature change, not a general disk performance setting.

**Warning:** Check the installed `tune2fs` manual before changing filesystem features. Some changes require the filesystem to be unmounted and checked with `e2fsck`.

## 6. SYSCTL

`sysctl` is used to view and change Linux kernel parameters.

These parameters are available through the `/proc/sys` interface.

### Display all kernel parameters

```bash
sudo sysctl -a
```

### Display one parameter

```bash
sysctl vm.swappiness
```

### Change a parameter temporarily

```bash
sudo sysctl -w vm.swappiness=10
```

The change is temporary and normally does not survive reboot.

### Make a setting persistent

Create a configuration file:

```bash
sudo nano /etc/sysctl.d/99-custom.conf
```

Example:

```text
vm.swappiness = 10
```

Apply the configuration:

```bash
sudo sysctl --system
```

**Important:** `vm.swappiness` controls the kernel's tendency to use Swap. It is not a direct disk speed setting.

## 7. Disk I/O Monitoring

### Display block devices

```bash
lsblk
```

### Display disk information

```bash
sudo fdisk -l
```

### Display device statistics

```bash
iostat -xz 1
```

Useful fields:
- `r/s`: Read requests per second.
- `w/s`: Write requests per second.
- `rMB/s`: Read throughput.
- `wMB/s`: Write throughput.
- `await`: Average I/O request time, including queue and service time.
- `%util`: Percentage of time the device was busy.

**Note:** `%util` near 100% does not always mean an SSD or NVMe device is saturated. Interpret it together with latency and throughput.

## 8. Storage Performance Testing

`fio` is a flexible tool for testing storage performance.

It can simulate different workloads, including:
- Sequential reads and writes
- Random reads and writes
- Different block sizes
- Multiple I/O jobs

Example:

```bash
fio --name=read-test \
    --filename=/mnt/test/fio-test.bin \
    --size=1G \
    --rw=read \
    --bs=1M \
    --direct=1 \
    --iodepth=16 \
    --runtime=30 \
    --time_based \
    --group_reporting
```

This example reads an existing test file.

**Warning:** Run performance tests only in a dedicated test directory or on test storage. Write tests can overwrite data if configured incorrectly. Never use an important disk or raw production device for experimental tests.

## 9. Interrupt Monitoring

Linux uses interrupts to communicate with hardware devices.

### Display interrupt counters

```bash
cat /proc/interrupts
```

This file shows interrupt counts for CPUs and devices.

### Monitor changes

```bash
watch -n 1 cat /proc/interrupts
```

`/proc/interrupts` is for monitoring, not for directly changing interrupt configuration.

## 10. Important Notes

- `hdparm` and `sdparm` are hardware-level tools.
- `tune2fs` works at the EXT filesystem level.
- `sysctl` manages kernel parameters.
- `iostat` monitors disk I/O.
- `fio` tests storage performance.
- Modern Linux kernels manage many hardware settings automatically.
- Do not change disk cache, power management, or filesystem features without checking hardware and filesystem support.
- Always measure performance before and after tuning.

**Remember:** Identify the performance problem before changing system settings.
