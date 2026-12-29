# AutoFS and Automatic NFS Mounting

## 1. What Is AutoFS?

AutoFS automatically mounts filesystems when users access specific directories.

- Mounts filesystems on demand.
- Automatically unmounts them after a period of inactivity.
- Supports network filesystems such as NFS.
- Reduces unnecessary permanent mounts.

**Important:** AutoFS manages automatic mounting. NFS provides network file sharing.

## 2. Install AutoFS

Debian / Ubuntu:

```bash
sudo apt update
sudo apt install autofs nfs-common
```

Check the service:

```bash
systemctl status autofs
```

Enable and start:

```bash
sudo systemctl enable --now autofs
```

## 3. AutoFS Configuration Files

Main configuration:

```bash
/etc/auto.master
```

This file defines mount points and their map files.

Example:

```text
/nfs    /etc/auto.nfs
```

Meaning:

- `/nfs`: Parent mount directory.
- `/etc/auto.nfs`: Map file containing NFS locations.

Create the map file:

```bash
sudo nano /etc/auto.nfs
```

Example:

```text
INFO    -fstype=nfs,rw    192.168.1.10:/information
```

Explanation:

- `INFO`: Directory name under `/nfs`.
- `fstype=nfs`: Filesystem type.
- `rw`: Read and write access.
- `192.168.1.10:/information`: NFS server and exported path.

The resulting path is:

```text
/nfs/INFO
```

## 4. Start and Test AutoFS

Restart the service after configuration changes:

```bash
sudo systemctl restart autofs
```

Check status:

```bash
systemctl status autofs
```

Access the NFS directory:

```bash
cd /nfs/INFO
ls -la
```

Accessing `/nfs/INFO` triggers the automatic mount.

Verify:

```bash
findmnt
mount
```

After the configured inactivity timeout, AutoFS automatically unmounts the NFS filesystem.

**Note:** The `/nfs` AutoFS parent mount can remain visible even when the NFS share itself is not mounted.

## 5. AutoFS Master Map Options

A master map entry can include options:

```text
/nfs    /etc/auto.nfs    --timeout=60
```

- `--timeout=60`: Unmount after 60 seconds of inactivity.
- `--ghost`: Show map directories even when they are not mounted.

Example:

```text
/nfs    /etc/auto.nfs    --timeout=60 --ghost
```

## 6. Important AutoFS Commands

| Command | Description |
|---|---|
| `systemctl status autofs` | Check service status |
| `systemctl restart autofs` | Restart AutoFS |
| `systemctl enable autofs` | Enable at boot |
| `systemctl reload autofs` | Reload configuration where supported |
| `automount -m` | Display active AutoFS maps |
| `findmnt` | Display mounted filesystems |
| `mount` | Show active mounts |
| `journalctl -u autofs` | View AutoFS logs |

## 7. NFS Troubleshooting

Check network connectivity:

```bash
ping 192.168.1.10
```

Check NFS exports when NFSv3 utilities are available:

```bash
showmount -e 192.168.1.10
```

Test a manual mount independently of AutoFS:

```bash
sudo mkdir -p /mnt/nfs-test
sudo mount -t nfs 192.168.1.10:/information /mnt/nfs-test
```

Verify:

```bash
findmnt /mnt/nfs-test
ls -la /mnt/nfs-test
```

Unmount the test mount:

```bash
sudo umount /mnt/nfs-test
```

Check logs:

```bash
journalctl -u autofs
journalctl -k
```

Common problems:

- NFS server is unreachable.
- Export path is incorrect.
- Client does not have permission to access the export.
- NFS version mismatch.
- Firewall blocks required NFS traffic.
- Incorrect AutoFS map syntax.
- UID/GID permissions do not match between client and server.

## 8. Windows Server NFS Configuration

For a Windows Server NFS server:

1. Install the File Server and Server for NFS roles.
2. Select the folder to share.
3. Open its NFS sharing properties.
4. Configure the NFS export and client permissions.
5. Configure authentication and identity mapping.
6. Verify that the Linux client can access the export.

Example NFS export:

```text
192.168.1.10:/information
```

This is the NFS source syntax used by Linux mount commands. It is not a normal Windows Run path.

**Security Notes:**

- Avoid anonymous access unless specifically required.
- Avoid granting root access to all clients.
- Restrict share permissions to trusted clients.
- Prefer Kerberos authentication where supported and appropriate.
- AUTH_SYS and unmapped access do not provide strong user authentication.

## Quick Reference

| File / Command | Purpose |
|---|---|
| `/etc/auto.master` | Main AutoFS configuration |
| `/etc/auto.nfs` | NFS map file |
| `/nfs/INFO` | Example automatic mount path |
| `systemctl restart autofs` | Restart service |
| `automount -m` | Display maps |
| `showmount -e SERVER` | List NFS exports when supported |
| `findmnt` | Verify mounts |
| `journalctl -u autofs` | Troubleshoot AutoFS |

## Important Notes

- AutoFS mounts filesystems on demand.
- AutoFS automatically unmounts inactive filesystems after a timeout.
- `/etc/auto.master` defines mount points and map files.
- Map files define remote filesystem locations.
- Manual NFS mounting is useful for troubleshooting.
- NFS permissions and UID/GID mapping affect file access.
- AutoFS does not replace NFS server configuration or security.
