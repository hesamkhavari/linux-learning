# Swap Space Management

## 1. What Is Swap?

Swap is disk space used by Linux as additional virtual memory.

- Linux moves less-used memory pages from RAM to Swap when needed.
- Swap can be a disk partition or a regular file.
- Swap is much slower than physical RAM.
- Swap helps the system handle memory pressure, but it does not replace RAM.
- SSD is generally faster than HDD for Swap, but Swap usage still depends on system workload.

**Important:** There is no fixed rule that Swap must be 1.5 or 2 times the RAM size. Choose its size based on workload, available storage, and hibernation requirements.

## 2. Check Memory and Swap

```bash
free -h
swapon --show
cat /proc/swaps
cat /proc/meminfo
vmstat 1
```

- `free -h`: Shows RAM and Swap usage.
- `swapon --show`: Lists active Swap areas.
- `/proc/swaps`: Shows active Swap devices and files.
- `/proc/meminfo`: Shows detailed memory information.
- `vmstat 1`: Monitors memory and Swap activity every second.

Legacy command:

```bash
swapon -s
```

Use `swapon --show` on modern systems.

## 3. Create a Swap File

Example: Create a 1 GB Swap File.

```bash
sudo dd if=/dev/zero of=/swapfile bs=1M count=1024 status=progress
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

Explanation:

- `dd`: Creates a file with the requested size.
- `chmod 600`: Allows only root to access the file.
- `mkswap`: Initializes the file as Swap space.
- `swapon`: Activates the Swap file.

Verify:

```bash
free -h
swapon --show
cat /proc/swaps
```

**Alternative:** `fallocate -l 1G /swapfile` can create a Swap file quickly on supported filesystems. However, file allocation behavior depends on the filesystem. Use the `dd` method as a portable option, and follow filesystem-specific instructions for Btrfs.

## 4. Make Swap Persistent

To activate Swap automatically at boot, add this line to `/etc/fstab`:

```text
/swapfile none swap defaults 0 0
```

Edit the file:

```bash
sudo nano /etc/fstab
```

Apply the configuration:

```bash
sudo swapon -a
```

Check:

```bash
swapon --show
```

**Important:** A Swap file activated with `swapon` only is not automatically persistent after reboot unless it is configured in `/etc/fstab` or through a systemd Swap unit.

## 5. Disable and Remove Swap

Disable a specific Swap file:

```bash
sudo swapoff /swapfile
```

Disable a specific Swap device:

```bash
sudo swapoff /dev/DEVICE
```

Disable all configured Swap areas:

```bash
sudo swapoff -a
```

Verify:

```bash
free -h
swapon --show
```

Remove a Swap file after disabling it:

```bash
sudo rm /swapfile
```

If it was configured in `/etc/fstab`, remove its entry as well.

**Warning:** `swapoff` may require enough free RAM to move the used Swap pages back into memory. Check available memory before disabling Swap.

## 6. Manage a Swap Partition

A Swap partition must be initialized before activation.

```bash
sudo mkswap /dev/DEVICE
sudo swapon /dev/DEVICE
```

To make it persistent, use its UUID in `/etc/fstab`:

```bash
sudo blkid /dev/DEVICE
```

Example entry:

```text
UUID=<swap-uuid> none swap defaults 0 0
```

Disable it:

```bash
sudo swapoff /dev/DEVICE
```

**Note:** Replace `/dev/DEVICE` with the actual Swap partition. Never copy an example device name without checking your system.

## 7. Swap Priority

Linux can use multiple Swap areas.

- Higher priority Swap areas are preferred.
- If priorities are equal, Linux can distribute usage across them.

Set priority when activating Swap:

```bash
sudo swapon --priority 10 /swapfile
```

Set priority in `/etc/fstab`:

```text
/swapfile none swap defaults,pri=10 0 0
```

Check priorities:

```bash
swapon --show
```

## 8. Swappiness

`vm.swappiness` controls how aggressively the kernel uses Swap compared with keeping memory pages in RAM.

Check the current value:

```bash
sysctl vm.swappiness
```

Set a temporary value:

```bash
sudo sysctl vm.swappiness=10
```

Make it persistent:

```bash
sudo nano /etc/sysctl.d/99-swappiness.conf
```

Add:

```text
vm.swappiness=10
```

Apply:

```bash
sudo sysctl --system
```

**Important:** Swappiness is not a percentage of RAM usage. A lower value generally makes the kernel less eager to swap, but the best value depends on the workload.

## 9. Troubleshooting

Check Swap status:

```bash
free -h
swapon --show
cat /proc/swaps
```

Check system memory pressure:

```bash
vmstat 1
```

Important `vmstat` columns:

- `si`: Swap pages read from disk.
- `so`: Swap pages written to disk.
- `free`: Free memory.
- `wa`: CPU time waiting for I/O.

Check kernel messages:

```bash
sudo dmesg | grep -i swap
journalctl -k | grep -i swap
```

Common problems:

- `swapon: ... has holes`: The Swap file has an unsupported file layout.
- `Permission denied`: Check ownership and permissions; a normal Swap file should use mode `600`.
- `Invalid argument`: Check the Swap signature, filesystem support, and file layout.
- `No space left on device`: Check available disk space.
- Swap cannot be disabled: The system may not have enough free RAM.

## 10. Useful Notes

- Swap can be a partition, file, or logical volume.
- Swap is not mounted like a normal filesystem.
- `df -h` does not show Swap usage.
- `mkswap` initializes Swap; `swapon` activates it.
- `swapoff` deactivates Swap.
- `swapon -a` activates Swap entries configured in `/etc/fstab`.
- `swapoff -a` disables all active Swap areas.
- Swap usage alone does not mean the system has a performance problem.
- Heavy and continuous Swap activity can indicate memory pressure.
- ZRAM provides compressed Swap in RAM and is different from disk-based Swap.

## Quick Reference

| Command | Description |
|---|---|
| `free -h` | Show memory and Swap usage |
| `swapon --show` | List active Swap areas |
| `cat /proc/swaps` | Show active Swap devices and files |
| `mkswap FILE` | Initialize a Swap file or partition |
| `swapon FILE` | Enable Swap |
| `swapoff FILE` | Disable Swap |
| `swapon -a` | Enable configured Swap areas |
| `swapoff -a` | Disable all Swap areas |
| `vmstat 1` | Monitor memory and Swap activity |
| `sysctl vm.swappiness` | Check swappiness |
| `sudo sysctl --system` | Apply sysctl configuration |

## Important Files

| File | Purpose |
|---|---|
| `/etc/fstab` | Persistent Swap configuration |
| `/proc/swaps` | Active Swap areas |
| `/proc/meminfo` | Memory information |
| `/etc/sysctl.d/` | Persistent kernel parameter configuration |
