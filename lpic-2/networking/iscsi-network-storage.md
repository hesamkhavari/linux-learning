# iSCSI Network Storage

## 1. Overview

iSCSI (Internet Small Computer Systems Interface) is a network storage protocol.

It transports SCSI commands over TCP/IP and provides remote block-level storage to clients.

- **iSCSI Target:** Storage server that provides block devices.
- **iSCSI Initiator:** Client that connects to the target.
- **LUN (Logical Unit Number):** A logical storage unit presented by the target.
- **IQN (iSCSI Qualified Name):** A unique identifier for an iSCSI target or initiator.
- **Default Port:** TCP 3260.

## 2. NFS vs iSCSI

| Feature | NFS | iSCSI |
|---|---|---|
| Storage type | File-based | Block-based |
| Client receives | Files and directories | Block device (LUN) |
| Filesystem | Managed by NFS server | Managed by initiator |
| Access | File-level | Block-level |
| Common use | Shared files and directories | Remote disks, databases, virtualization |

**Important:**
- NFS exports directories from a server filesystem.
- iSCSI presents a block device to the client.
- The initiator can create partitions and filesystems on the presented LUN.
- The target still controls and provides the underlying storage.

## 3. iSCSI and Clustering

iSCSI can provide shared block storage for clustered servers.

Common uses:
- High Availability (HA)
- Shared storage for virtualization
- Database clusters
- Storage consolidation

**Important:** Shared storage alone does not create a cluster.

Multiple servers must coordinate access using a cluster-aware filesystem or a suitable locking mechanism. Mounting a normal EXT4 filesystem on the same LUN from multiple servers simultaneously can corrupt data.

## 4. iSCSI Target Configuration (Server)

Example environment:

- Target IP: `192.168.1.101`
- Target IQN: `iqn.2026-12.com.example:storage.target1`
- Storage size: `200M`

### Install targetcli

RHEL-based systems:

```bash
sudo dnf install targetcli
```

Start and enable the target service:

```bash
sudo systemctl enable --now target
systemctl status target
```

### Create a Backstore

A backstore provides the storage resource used by the target.

For a lab, create a file-backed storage object:

```bash
sudo mkdir -p /var/lib/iscsi-disks
sudo targetcli
```

Inside `targetcli`:

```text
/backstores/fileio create name=hesam file_or_dev=/var/lib/iscsi-disks/lun1.img size=200M
```

### Create an iSCSI Target

```text
/iscsi create iqn.2026-12.com.example:storage.target1
```

### Create a Network Portal

Use the target server's actual IP address:

```text
/iscsi/iqn.2026-12.com.example:storage.target1/tpg1/portals create 192.168.1.101 3260
```

### Create a LUN

```text
/iscsi/iqn.2026-12.com.example:storage.target1/tpg1/luns create /backstores/fileio/hesam
```

### Configure Initiator Access

On the client, find its Initiator IQN:

```bash
cat /etc/iscsi/initiatorname.iscsi
```

On the target, create an ACL using that exact Initiator IQN:

```text
/iscsi/iqn.2026-12.com.example:storage.target1/tpg1/acls create iqn.2026-12.com.example:client01
```

Replace the example ACL name with the actual client IQN.

### Save Configuration

```text
saveconfig
ls
exit
```

The configuration is normally stored in:

```text
/etc/target/saveconfig.json
```

## 5. Configure the Firewall (Server)

For firewalld:

```bash
sudo firewall-cmd --permanent --add-port=3260/tcp
sudo firewall-cmd --reload
sudo firewall-cmd --list-ports
```

Verify the listening port:

```bash
sudo ss -lntp
```

Allow access only from trusted storage networks and authorized clients.

## 6. iSCSI Initiator Configuration (Client)

### Install open-iscsi

Debian / Ubuntu:

```bash
sudo apt update
sudo apt install open-iscsi
```

### Check Initiator IQN

```bash
cat /etc/iscsi/initiatorname.iscsi
```

### Discover Available Targets

```bash
sudo iscsiadm -m discovery -t sendtargets -p 192.168.1.101
```

This command discovers targets provided by the server.

### Login to the Target

```bash
sudo iscsiadm -m node \
  -T iqn.2026-12.com.example:storage.target1 \
  -p 192.168.1.101:3260 \
  --login
```

### Verify the Connection

```bash
sudo iscsiadm -m session
lsblk
```

The remote LUN should appear as a new block device.

## 7. Make the Connection Persistent

Configure automatic login after reboot:

```bash
sudo iscsiadm -m node \
  -T iqn.2026-12.com.example:storage.target1 \
  -p 192.168.1.101:3260 \
  --op update \
  -n node.startup \
  -v automatic
```

Enable the required services on Debian / Ubuntu:

```bash
sudo systemctl enable --now iscsid open-iscsi
```

Service names may differ between distributions.

## 8. Use the Remote Disk

After login, identify the new device:

```bash
lsblk
sudo fdisk -l
```

For a new, empty LUN, create a filesystem on the client:

```bash
sudo mkfs.ext4 /dev/sdb
```

Mount it:

```bash
sudo mkdir -p /mnt/iscsi
sudo mount /dev/sdb /mnt/iscsi
```

**Warning:** `/dev/sdb` is only an example. Identify the correct LUN before formatting. `mkfs` destroys existing filesystem data.

## 9. Disconnect from the Target

First, unmount the filesystem:

```bash
sudo umount /mnt/iscsi
```

Then log out:

```bash
sudo iscsiadm -m node \
  -T iqn.2026-12.com.example:storage.target1 \
  -p 192.168.1.101:3260 \
  --logout
```

Check active sessions:

```bash
sudo iscsiadm -m session
```

## 10. Useful Commands

| Command | Purpose |
|---|---|
| `targetcli` | Configure iSCSI targets. |
| `targetcli ls` | Display target configuration. |
| `targetcli status` | Show target service status. |
| `iscsiadm -m discovery -t sendtargets -p IP` | Discover targets. |
| `iscsiadm -m session` | Display active sessions. |
| `iscsiadm -m node` | Display discovered nodes. |
| `iscsiadm -m session --rescan` | Rescan active sessions. |
| `lsblk` | Display block devices. |
| `ss -lntp` | Display listening TCP ports. |
| `journalctl -u iscsid` | Check iSCSI service logs. |
| `journalctl -u target` | Check target service logs. |

## 11. Security and Troubleshooting

### Security

- Use ACLs to allow only authorized Initiators.
- Use CHAP authentication when appropriate.
- Restrict TCP port 3260 to trusted networks.
- Use a dedicated storage network where possible.
- Do not enable anonymous or unrestricted access in production.
- Do not use unauthenticated demo mode for production systems.

### Troubleshooting

| Problem | What to check |
|---|---|
| Target not discovered | IP address, firewall, target service, TCP 3260 |
| Login failed | IQN, ACL, authentication settings |
| LUN not visible | Target LUN mapping, active session, `lsblk` |
| Connection lost | Network connectivity, logs, target availability |
| Filesystem problems | Mount status, filesystem health, storage connectivity |

Useful diagnostic commands:

```bash
ip addr
ip route
ping 192.168.1.101
nc -zv 192.168.1.101 3260
sudo iscsiadm -m session
sudo journalctl -u iscsid -n 50
dmesg | tail -50
```

**Remember:** iSCSI provides remote block storage. The Initiator manages the filesystem, but the Target provides and controls the underlying storage resource.
