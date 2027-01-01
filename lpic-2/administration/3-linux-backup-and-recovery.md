# Linux Backup and Recovery

## 1. Overview

Backup is a copy of important data used for recovery after data loss or system failure.

In production environments, backup tools are used to automate and manage backups.

## 2. What to Backup?

**Important directories:**

| Directory | Purpose |
|---|---|
| `/etc/` | System configuration |
| `/home/` | User data |
| `/var/spool/` | Queues and spool data |
| `/usr/local/` | Manually installed software |
| `/var/lib/` | Application and service data |
| `/var/log/` | System and application logs |
| `/opt/` | Optional software |

**Usually not backed up as normal data:**

- `/proc/`: Virtual kernel information.
- `/sys/`: Virtual kernel and device information.
- `/dev/`: Device nodes.
- `/run/`: Runtime data.
- `/tmp/`: Temporary files.

`/usr/` is often restored from distribution packages, but custom software and configuration should be considered separately.

## 3. Backup Storage

Backup destinations can include:

- External disks.
- NAS storage.
- Remote backup servers.
- Tape storage.
- Cloud storage.
- Network storage such as NFS or iSCSI.

**Important:** Keep backups separate from the original system. Use off-site or offline copies to protect against hardware failure, ransomware, and other incidents.

## 4. Backup Tools

Common Linux backup solutions:

- **Amanda:** Network backup and recovery.
- **Bacula:** Enterprise backup management.
- **BackupPC:** Centralized backup for multiple computers.
- **rsync:** File synchronization and backup.
- **tar:** Archive creation.
- **Restic / BorgBackup:** Deduplicated and encrypted backups.

## 5. Backup with tar

Create an archive:

```bash
tar -cvf files.tar Desktop/
```

Options:

- `-c`: Create archive.
- `-v`: Verbose output.
- `-f`: Archive filename.

Create a compressed archive:

```bash
tar -czvf files.tar.gz Desktop/
```

Extract an archive:

```bash
tar -xvf files.tar
tar -xzvf files.tar.gz
```

List archive contents:

```bash
tar -tf files.tar
tar -tzf files.tar.gz
```

Extract to a specific directory:

```bash
tar -xzvf files.tar.gz -C /tmp/restore/
```

## 6. Backup with rsync

`rsync` synchronizes files locally or over a network.

Basic syntax:

```bash
rsync [options] source destination
```

Copy a directory to a remote server:

```bash
rsync -avh Desktop/ user@192.168.1.150:/home/user/Desktop/
```

Useful options:

- `-a`: Archive mode; preserves common file attributes and copies recursively.
- `-v`: Verbose output.
- `-h`: Human-readable sizes.
- `-z`: Compress data during transfer.
- `-n`: Dry run; show changes without copying.
- `--delete`: Delete destination files that do not exist in the source.

Test changes before transferring:

```bash
rsync -avhn Desktop/ user@192.168.1.150:/home/user/Desktop/
```

Synchronize directories:

```bash
rsync -avh Desktop/ user@192.168.1.150:/home/user/Desktop/
```

**Important:** Trailing slash matters:

```bash
rsync -av Desktop/ backup/
```

Copies the contents of `Desktop` into `backup`.

```bash
rsync -av Desktop backup/
```

Copies the `Desktop` directory itself into `backup`.

## 7. Remote Backup with SSH

`rsync` can use SSH for secure network transfers.

```bash
rsync -avz -e ssh /home/user/Documents/ user@192.168.1.150:/backup/Documents/
```

Test SSH connectivity:

```bash
ssh user@192.168.1.150
```

SSH authentication must be configured before remote transfer.

## 8. Tape Backup

Traditional Linux tape devices:

```text
/dev/st0
/dev/nst0
```

- `/dev/st0`: Rewinding tape device.
- `/dev/nst0`: Non-rewinding tape device.

Tape management tool:

```bash
mt
```

Examples:

```bash
mt -f /dev/nst0 status
mt -f /dev/nst0 rewind
```

Tape devices are used in some enterprise backup environments.

## 9. Important Backup Concepts

- **Full Backup:** Copies all selected data.
- **Incremental Backup:** Copies changes since the last backup.
- **Differential Backup:** Copies changes since the last full backup.
- **Retention:** How long backups are kept.
- **Restore:** Recovering data from a backup.
- **Off-site Backup:** Keeping a copy at another location.

### Backup Best Practices

- Follow the 3-2-1 backup rule:
  - 3 copies of data.
  - 2 different storage types.
  - 1 copy off-site.
- Encrypt sensitive backups.
- Protect backup access.
- Schedule backups regularly.
- Test restore operations.
- Monitor backup success and failures.

## 10. Important Notes

- `tar` creates archives but does not automatically manage backup schedules.
- `rsync` synchronizes files; it is not automatically a versioned backup system.
- `rsync --delete` can remove destination files. Test with `--dry-run` first.
- iSCSI provides block storage over a network; it is not a backup solution by itself.
- A remote backup server or NAS can be used as backup storage.
- A backup is useful only if it can be restored successfully.

## 11. Practical Lab

Use two Linux VMs:

1. Create test files in the source VM.
2. Create a compressed backup using `tar`.
3. Extract the archive and verify the files.
4. Configure SSH access to the second VM.
5. Transfer files using `rsync`.
6. Modify a source file and run rsync again.
7. Test `rsync --dry-run`.
8. Restore the data and verify its contents.

**Goal:** Learn basic backup, remote synchronization, and recovery operations.
