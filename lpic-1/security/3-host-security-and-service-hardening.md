# Host Security and Service Hardening

## 1. Shadow Password System

Linux stores user account information in two main files:

- `/etc/passwd`: Stores basic account information.
- `/etc/shadow`: Stores password hashes and password aging information.

### /etc/passwd

```bash
cat /etc/passwd
ls -l /etc/passwd
```

Format:

```text
username:x:UID:GID:comment:home_directory:login_shell
```

The `x` means the password hash is stored in `/etc/shadow`.

### /etc/shadow

```bash
sudo cat /etc/shadow
sudo ls -l /etc/shadow
```

- Contains password hashes, not normally plain-text passwords.
- Stores password expiration and aging information.
- Access is restricted to privileged users.

A typical entry has nine fields:

```text
username:password:last_change:min:max:warn:inactive:expire:reserved
```

Important password field values:

- `!` or `!` before a hash: Password is locked.
- `*`: Password-based Unix login is disabled.
- Empty field: May allow passwordless authentication; it is unsafe.

### Useful Commands

```bash
sudo passwd username
sudo passwd -l username
sudo passwd -u username
sudo passwd -S username
sudo chage -l username
```

**Important:** Locking a password does not always disable other authentication methods, such as SSH keys.

---

## 2. Host Hardening

Host hardening means reducing security risks by disabling unnecessary services and limiting access.

### Check Running Services

```bash
systemctl --type=service --state=running
systemctl list-unit-files --type=service
systemctl --failed
```

### Check Listening Ports

```bash
sudo ss -tulnp
sudo lsof -i -P -n
```

### Stop a Service Temporarily

```bash
sudo systemctl stop apache2
sudo systemctl start apache2
sudo systemctl restart apache2
```

RHEL-based systems may use:

```bash
sudo systemctl stop httpd
sudo systemctl start httpd
```

### Disable a Service at Boot

```bash
sudo systemctl disable apache2
sudo systemctl enable apache2
```

Stop now and disable at boot:

```bash
sudo systemctl disable --now apache2
```

Prevent a service from being started manually or automatically:

```bash
sudo systemctl mask apache2
sudo systemctl unmask apache2
```

**Difference:**

- `stop`: Stops the service now.
- `disable`: Prevents automatic startup at boot.
- `mask`: Prevents the service from being started, even manually, until unmasked.

### Check Service Status

```bash
systemctl status apache2
systemctl is-active apache2
systemctl is-enabled apache2
```

### Legacy Commands

Older SysVinit systems used:

```bash
service httpd stop
service httpd start

chkconfig --list httpd
chkconfig httpd off
chkconfig httpd on

update-rc.d apache2 remove
```

These are legacy methods. Modern Linux systems generally use `systemctl`.

**Security note:** Before disabling a service, identify its purpose and dependencies. Do not disable services just because their names are unfamiliar.

---

## 3. /etc/nologin

The `/etc/nologin` file can prevent non-root users from logging in during maintenance.

Example:

```bash
sudo nano /etc/nologin
```

Message:

```text
Sorry! The system is under maintenance.
Please try again later.
```

Remove the file when maintenance is complete:

```bash
sudo rm /etc/nologin
```

This behavior is commonly implemented through PAM's `pam_nologin` module.

### nologin Shell

Another related mechanism is `/sbin/nologin`:

```bash
sudo usermod -s /usr/sbin/nologin username
```

It prevents that account from obtaining a normal interactive login shell.

**Difference:**

- `/etc/nologin`: Temporarily blocks most non-root logins system-wide.
- `nologin` shell: Prevents normal interactive login for a specific account.

---

## 4. TCP Wrappers

TCP Wrappers is an older access-control mechanism for network services.

It checks client addresses before allowing or denying connections to supported services.

Main configuration files:

```text
/etc/hosts.allow
/etc/hosts.deny
```

### Rule Syntax

```text
daemon_list : client_list
```

Example:

```text
sshd: 10.10.10.10
tftpd: 10.10.10.20
```

Allow all clients for a service:

```text
sshd: ALL
```

Deny all clients by default:

```text
ALL: ALL
```

### Access Evaluation Order

1. Check `/etc/hosts.allow`.
2. If no matching rule is found, check `/etc/hosts.deny`.
3. If neither file matches, access is allowed.

Example:

`/etc/hosts.allow`

```text
sshd: 10.10.10.10
```

`/etc/hosts.deny`

```text
ALL: ALL
```

Only the specified SSH client is allowed by these rules.

**Important:** TCP Wrappers only works when the service supports it or is integrated with `libwrap`. Many modern services and distributions no longer support it by default. Do not assume these files protect SSH or other services.

### Modern Alternatives

Use:

- Firewall rules with `nftables` or `firewalld`.
- Application-specific access controls.
- SSH configuration such as `AllowUsers`, `AllowGroups` and `Match`.

---

## 5. Super Servers: inetd and xinetd

A Super Server listens for incoming network connections and starts the required service when a connection arrives.

Instead of keeping many services running all the time, it can start them on demand.

### Main Super Servers

- `inetd`: Traditional Internet service daemon.
- `xinetd`: Extended version of inetd with additional access-control and logging features.

### xinetd Configuration

Main configuration:

```text
/etc/xinetd.conf
```

Service configurations:

```text
/etc/xinetd.d/
```

Example:

```bash
cat /etc/xinetd.conf
ls -l /etc/xinetd.d/
```

A service configuration can contain:

```text
service example
{
    disable     = yes
    socket_type = stream
    protocol    = tcp
    wait        = no
    user        = root
    server      = /path/to/server
}
```

Important directives:

- `disable`: Enables or disables the service.
- `socket_type`: Socket type, such as `stream` or `dgram`.
- `protocol`: Network protocol.
- `wait`: Controls whether the server waits for the service process.
- `user`: User that runs the service.
- `server`: Program started for the service.

### Modern Alternative: systemd Socket Activation

Modern systemd can listen on sockets and start services when connections arrive.

Useful commands:

```bash
systemctl list-sockets
systemctl status example.socket
systemctl status example.service
```

`xinetd` and `inetd` are mainly legacy topics in modern Linux administration.

---

## 6. Network Service Verification

Use these commands to check services on systems you own or are authorized to administer.

### Check Local Ports

```bash
nmap 127.0.0.1
nmap -sV 127.0.0.1
```

### Check Specific Ports on an Authorized Host

```bash
nmap -p 22,80,443 172.16.1.100
```

### Verify a Service

```bash
systemctl status apache2
sudo ss -tulpn
```

A port scan can show whether a port appears open, closed or filtered. It does not by itself prove that a service is secure.

---

## 7. Important Security Commands

| Command | Purpose |
|---|---|
| `systemctl status NAME` | Check service status |
| `systemctl disable --now NAME` | Stop and disable a service |
| `systemctl mask NAME` | Prevent service activation |
| `systemctl list-units --type=service` | List loaded services |
| `systemctl list-sockets` | List systemd sockets |
| `ss -tulnp` | Show listening TCP/UDP ports |
| `lsof -i -P -n` | Show network connections |
| `passwd -l USER` | Lock password |
| `passwd -u USER` | Unlock password |
| `chage -l USER` | Show password aging |
| `cat /etc/passwd` | Show account information |
| `sudo cat /etc/shadow` | Show protected password data |
| `nmap 127.0.0.1` | Check local ports |

## Important Notes

- Never edit `/etc/shadow` manually. Use `passwd` and `chage`.
- Keep `/etc/shadow` readable only by privileged users.
- Disable unnecessary services to reduce the attack surface.
- Use firewalls and application-level access controls instead of relying on legacy TCP Wrappers.
- `inetd`, `xinetd`, `chkconfig` and `update-rc.d` are useful to recognize in older systems, but `systemd` is the standard service manager on most modern Linux distributions.
- Always verify service status and listening ports after changing service configuration.
