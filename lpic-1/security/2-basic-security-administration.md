# Basic Security Administration

## 1. SUID and SGID Auditing

SUID and SGID are special permission bits in Linux.

- **SUID (4000):** Runs an executable with the file owner's privileges.
- **SGID (2000):** Runs an executable with the file group's privileges. On directories, new files inherit the directory group.
- **Sticky Bit (1000):** On directories, users can normally delete only their own files.

### Find SUID Files

```bash
sudo find / -type f -perm -4000 -ls 2>/dev/null
```

### Find SGID Files

```bash
sudo find / -type f -perm -2000 -ls 2>/dev/null
```

### Find Files with SUID or SGID

```bash
sudo find / -type f -perm /6000 -ls 2>/dev/null
```

### Find Files with Both Bits

```bash
sudo find / -type f -perm -6000 -ls 2>/dev/null
```

### Check Specific Files

```bash
ls -l /usr/bin/passwd
ls -l /bin/mount
```

Permission examples:

```text
-rwsr-xr-x
-rwxr-sr-x
```

- `s`: Special bit and execute permission are set.
- `S`: Special bit is set, but execute permission is not set.

**Security Note:** Audit unexpected SUID/SGID files. Do not remove special permissions without understanding their purpose.

---

## 2. Password Management

Linux provides `passwd`, `usermod` and `chage` for password management.

### Change a Password

```bash
passwd
sudo passwd hesam
```

### Lock and Unlock a Password

```bash
sudo usermod -L hesam
sudo usermod -U hesam
```

Alternative:

```bash
sudo passwd -l hesam
sudo passwd -u hesam
```

**Note:** Locking a password does not necessarily disable SSH keys or every other login method.

### Check Password Status

```bash
sudo passwd -S hesam
sudo chage -l hesam
```

### Password Aging

`chage` manages password aging information.

```bash
sudo chage hesam
sudo chage -l hesam
```

Important options:

| Option | Description |
|---|---|
| `-m` | Minimum password age |
| `-M` | Maximum password age |
| `-W` | Warning period |
| `-I` | Inactive period after password expiration |
| `-E` | Account expiration date |
| `-d` | Last password change date |

Example:

```bash
sudo chage -m 1 -M 90 -W 7 hesam
```

Force a password change at next login:

```bash
sudo chage -d 0 hesam
```

---

## 3. Resource Limits

Resource limits control how much system resources users and processes can use.

### Temporary Limits: ulimit

```bash
ulimit -a
```

Display current shell resource limits.

Useful examples:

```bash
ulimit -n
ulimit -u
ulimit -f
ulimit -f 0
```

- `-n`: Maximum open file descriptors.
- `-u`: Maximum user processes.
- `-f`: Maximum file size.

Changes made with `ulimit` usually affect the current shell and its child processes.

### Permanent Limits: limits.conf

Configuration file:

```bash
sudo nano /etc/security/limits.conf
```

Syntax:

```text
<domain> <type> <item> <value>
```

- `domain`: User, group or wildcard.
- `type`: `soft` or `hard`.
- `item`: Resource name.
- `value`: Limit value.

Examples:

```text
*       soft   core       0
root    hard   core       10000
@student hard  nproc      100
hesam   hard   maxlogins  1
ftp     hard   nproc      50
```

Important items:

- `core`: Core file size.
- `nproc`: Maximum number of processes.
- `nofile`: Maximum open file descriptors.
- `maxlogins`: Maximum simultaneous logins per user.
- `maxsyslogins`: Maximum simultaneous system logins.

**Important:**
- `soft` is the current limit.
- `hard` is the maximum limit a user can set.
- `@student` represents a group.
- `*` represents users generally, not root.
- PAM must apply `pam_limits` for these settings to take effect.
- Some systemd services need resource limits configured through systemd unit settings instead.

Avoid setting very restrictive limits without testing; they can prevent users or applications from working.

---

## 4. Open Ports and Network Auditing

Open ports show which services are listening for network connections.

### Modern Tool: ss

```bash
ss -tuln
sudo ss -tulpn
```

Options:

- `-t`: TCP
- `-u`: UDP
- `-l`: Listening sockets
- `-n`: Numeric addresses and ports
- `-p`: Process information

### lsof

Displays open files and network connections.

```bash
sudo lsof -i
sudo lsof -i :22
sudo lsof -iTCP -sTCP:LISTEN
```

### Legacy Tool: netstat

```bash
netstat -tuna
netstat -tuln
```

`netstat` belongs to the older net-tools package. Prefer `ss` on modern systems.

### nmap

Nmap is a network scanning tool used to discover hosts and open ports.

Scan the local system:

```bash
nmap 127.0.0.1
```

Scan selected ports:

```bash
nmap -p 22,80,443 127.0.0.1
```

Detect service versions:

```bash
nmap -sV 127.0.0.1
```

Check whether a host is available:

```bash
nmap -sn 172.16.1.100
```

**Security Note:** Only scan your own systems or systems for which you have explicit authorization.

---

## 5. Sudo Configuration

`sudo` allows authorized users to execute commands with elevated privileges.

### Check Sudo Permissions

```bash
sudo -l
```

### Edit Sudo Configuration

```bash
sudo visudo
```

`visudo` checks the syntax before saving the configuration.

### Add a User to the Sudo Group

Debian / Ubuntu:

```bash
sudo usermod -aG sudo hesam
```

RHEL / Fedora:

```bash
sudo usermod -aG wheel hesam
```

Check group membership:

```bash
id hesam
groups hesam
```

### Sudoers Syntax

```text
user  host=(runas_user:runas_group) commands
```

Example:

```text
hesam ALL=(ALL:ALL) ALL
```

Meaning:

- `hesam`: Username
- First `ALL`: All hosts
- `(ALL:ALL)`: Any target user and group
- Last `ALL`: All commands

### Group Permissions

```text
%student ALL=(ALL:ALL) ALL
```

### NOPASSWD

Allow a user to run commands without entering a password:

```text
hesam ALL=(ALL:ALL) NOPASSWD: ALL
```

Use this carefully. It gives the user broad administrative access without a password prompt.

### Recommended: Separate Sudoers File

```bash
sudo visudo -f /etc/sudoers.d/hesam
```

Add the required rule and save.

**Important:** Use `visudo` for all sudoers changes. Avoid editing `/etc/sudoers` directly with a normal text editor.

---

## 6. Important Security Commands

```bash
id hesam
who
w
last
getent passwd hesam
sudo -l
find / -type f -perm -4000 2>/dev/null
sudo ss -tulpn
sudo lsof -i
```

These commands help inspect users, sessions, permissions and network services.

## 7. Important Notes

- SUID and SGID files should be audited regularly.
- `chage` manages password aging and expiration.
- `ulimit` applies temporary resource limits to a shell.
- `/etc/security/limits.conf` defines PAM-based user limits.
- `ss` is preferred over `netstat`.
- `lsof -i` displays network-related open files.
- `nmap` helps audit authorized systems and services.
- `visudo` safely edits sudoers configuration.
- Locking a password does not necessarily disable every login method.
- Use least privilege when assigning sudo access.

## Useful References

```bash
man find
man passwd
man chage
man limits.conf
man ulimit
man ss
man lsof
man nmap
man sudoers
man visudo
```
