# Encryption and Secure Remote Access

## 1. Encryption Basics

Encryption converts readable data (plaintext) into unreadable data (ciphertext).

Decryption converts ciphertext back into plaintext.

### Types of Encryption

| Type | Keys | Main Use |
|---|---|---|
| Symmetric | One shared key | Fast data encryption |
| Asymmetric | Public and private key | Key exchange, authentication, signatures |

### Symmetric Encryption

- Uses one shared secret key.
- The sender and receiver must both know the key.
- Fast and suitable for large files.

Examples: AES, ChaCha20.

### Asymmetric Encryption

Uses a key pair:

- **Public key:** Can be shared with others.
- **Private key:** Must remain secret.

Main uses:

- Encryption: Encrypt with the recipient's public key; decrypt with their private key.
- Digital signature: Sign with the sender's private key; verify with their public key.

Examples: RSA, Ed25519, ECDSA.

### Hybrid Encryption

Many secure systems combine both methods:

1. Asymmetric cryptography helps establish or protect a session key.
2. Symmetric encryption protects the actual data.
3. This provides security and good performance.

**Important:** A public key does not prove its owner's identity by itself. You must verify that the key really belongs to the expected person or server.

---

## 2. SSH (Secure Shell)

SSH provides secure remote login and communication over an encrypted connection.

Main components:

- SSH Client: Connects to a remote system.
- SSH Server (`sshd`): Accepts incoming connections.
- Default TCP port: `22`.

### Install OpenSSH

Debian / Ubuntu:

```bash
sudo apt update
sudo apt install openssh-client openssh-server
```

RHEL / Fedora:

```bash
sudo dnf install openssh-clients openssh-server
```

Start and enable the SSH server:

```bash
sudo systemctl enable --now ssh
```

On RHEL-based systems:

```bash
sudo systemctl enable --now sshd
```

Check status:

```bash
systemctl status ssh
systemctl status sshd
```

### SSH Configuration Files

| File | Purpose |
|---|---|
| `/etc/ssh/sshd_config` | SSH server configuration |
| `/etc/ssh/ssh_config` | SSH client configuration |
| `~/.ssh/authorized_keys` | Public keys allowed to log in |
| `~/.ssh/known_hosts` | Previously trusted server host keys |
| `/etc/ssh/ssh_known_hosts` | System-wide known host keys |

### Configure the SSH Server

Edit:

```bash
sudo nano /etc/ssh/sshd_config
```

Useful settings:

```text
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication yes
X11Forwarding no
```

These are examples, not universal defaults. Keep a secure authentication method available before disabling password login.

Validate configuration:

```bash
sudo sshd -t
```

Apply changes:

```bash
sudo systemctl reload ssh
```

On RHEL:

```bash
sudo systemctl reload sshd
```

**Security note:** Avoid enabling `PermitRootLogin yes` for normal administration. Prefer a regular user with controlled `sudo` access.

---

## 3. Connect to a Remote Server

Basic syntax:

```bash
ssh username@server_ip
```

Example:

```bash
ssh hesam@172.16.1.106
```

Connect using a different port:

```bash
ssh -p 2222 hesam@172.16.1.106
```

Run a remote command:

```bash
ssh hesam@172.16.1.106 "hostname"
```

Disconnect:

```bash
exit
```

### First Connection and Host Keys

The SSH server presents its host public key to the client.

The client checks this key against `~/.ssh/known_hosts`.

On the first connection, SSH may ask whether you trust the server key.

Before accepting it, verify its fingerprint through a trusted channel.

Show server fingerprints locally:

```bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

View known hosts:

```bash
ssh-keygen -F 172.16.1.106
```

Remove an old host key entry:

```bash
ssh-keygen -R 172.16.1.106
```

**Important:** If a server's host key changes unexpectedly, do not blindly accept the new key. Verify the change first.

---

## 4. SSH Key Authentication

SSH supports authentication using a public/private key pair.

- The private key stays on the client.
- The public key is placed in the server user's `authorized_keys`.
- The client proves possession of the private key without sending it to the server.

### Generate a Key Pair

Recommended modern choice:

```bash
ssh-keygen -t ed25519
```

Alternative RSA:

```bash
ssh-keygen -t rsa -b 4096
```

Default files:

```text
~/.ssh/id_ed25519       # Private key
~/.ssh/id_ed25519.pub   # Public key
```

Set a strong passphrase when prompted.

### Key Permissions

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
```

Never share the private key.

### Copy the Public Key to the Server

```bash
ssh-copy-id hesam@172.16.1.106
```

Specify a key:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub hesam@172.16.1.106
```

The server stores the public key in:

```text
~/.ssh/authorized_keys
```

Check the file:

```bash
cat ~/.ssh/authorized_keys
```

Connect:

```bash
ssh hesam@172.16.1.106
```

If the private key has a passphrase, SSH may ask for it unless an agent is managing the key.

**Important:** Never copy your private key to the server. Only transfer the `.pub` file.

---

## 5. ssh-agent

`ssh-agent` keeps unlocked private keys available in memory.

This avoids entering the key passphrase repeatedly.

Start an agent:

```bash
eval "$(ssh-agent -s)"
```

Add a private key:

```bash
ssh-add ~/.ssh/id_ed25519
```

List loaded keys:

```bash
ssh-add -l
```

Remove a key:

```bash
ssh-add -d ~/.ssh/id_ed25519
```

Remove all keys:

```bash
ssh-add -D
```

**Important:** The agent does not store your private key on the server. It provides local access to the key while the agent is running.

---

## 6. SSH File Transfer

### SCP

SCP copies files over SSH.

Copy a local file to a remote server:

```bash
scp file.txt hesam@172.16.1.106:/home/hesam/
```

Copy a remote file to the local system:

```bash
scp hesam@172.16.1.106:/home/hesam/file.txt .
```

Copy a directory:

```bash
scp -r myfolder hesam@172.16.1.106:/home/hesam/
```

Use a custom SSH port:

```bash
scp -P 2222 file.txt hesam@172.16.1.106:/home/hesam/
```

### SFTP

Interactive file transfer:

```bash
sftp hesam@172.16.1.106
```

Useful commands inside SFTP:

```text
ls
pwd
cd
get file.txt
put file.txt
exit
```

---

## 7. SSH Port Forwarding (Tunneling)

SSH tunneling sends traffic through an encrypted SSH connection.

### Local Port Forwarding (-L)

Syntax:

```bash
ssh -L local_port:destination_host:destination_port user@ssh_server
```

Example:

```bash
ssh -N -L 8888:127.0.0.1:80 hesam@172.16.1.104
```

Then open this address on the client:

```text
http://127.0.0.1:8888
```

The client connects to its local port `8888`; SSH forwards traffic through the server to its own port `80`.

Options:

- `-L`: Local forwarding.
- `-N`: Do not run a remote command.
- `-f`: Run SSH in the background after authentication.

### Remote Port Forwarding (-R)

Syntax:

```bash
ssh -R remote_port:destination_host:destination_port user@ssh_server
```

This makes a service reachable through a port on the SSH server, subject to server configuration and access controls.

### Dynamic Port Forwarding (-D)

Creates a local SOCKS proxy:

```bash
ssh -D 1080 -N hesam@172.16.1.104
```

Configure an application to use SOCKS5 at:

```text
127.0.0.1:1080
```

Use tunnels only for systems and services you are authorized to access.

---

## 8. X11 Forwarding

X11 forwarding allows a graphical application running on a remote Linux system to display on the local machine.

Connect:

```bash
ssh -X hesam@172.16.1.106
```

Run a graphical application:

```bash
xterm
```

Trusted X11 forwarding:

```bash
ssh -Y hesam@172.16.1.106
```

Server configuration may require:

```text
X11Forwarding yes
```

**Important:**

- A working X server is required on the local machine.
- The remote system needs the relevant graphical application and X11 support.
- `-Y` is more permissive than `-X`; use it only when you trust the remote host.
- X11 forwarding is not the same as remote desktop access.

---

## 9. GPG (GNU Privacy Guard)

GPG is used for encryption, decryption, digital signatures and key management.

It uses OpenPGP public-key cryptography and supports symmetric encryption too.

### Install GPG

Debian / Ubuntu:

```bash
sudo apt install gnupg
```

RHEL / Fedora:

```bash
sudo dnf install gnupg2
```

### Generate a Key Pair

```bash
gpg --full-generate-key
```

List public keys:

```bash
gpg --list-keys
```

List private keys:

```bash
gpg --list-secret-keys
```

Show key fingerprints:

```bash
gpg --fingerprint
```

### Export a Public Key

```bash
gpg --armor --export "hesam@example.com" > hesam-public.asc
```

Share this public key with the intended recipient.

### Import Another User's Public Key

```bash
gpg --import recipient-public.asc
```

Check the imported key and verify its fingerprint with its owner through a trusted channel:

```bash
gpg --list-keys
gpg --fingerprint recipient@example.com
```

### Encrypt a File

Encrypt for a recipient:

```bash
gpg --output secret.txt.gpg \
    --encrypt \
    --recipient recipient@example.com \
    secret.txt
```

The recipient needs the matching private key to decrypt the file.

To decrypt your own file later, include your own public key as a recipient when encrypting:

```bash
gpg --encrypt -r recipient@example.com -r hesam@example.com secret.txt
```

### Decrypt a File

```bash
gpg --output secret.txt --decrypt secret.txt.gpg
```

### Symmetric Encryption

Encrypt using a passphrase instead of a recipient's public key:

```bash
gpg --symmetric secret.txt
```

Decrypt:

```bash
gpg --output secret.txt --decrypt secret.txt.gpg
```

### Digital Signatures

Create a detached signature:

```bash
gpg --detach-sign file.txt
```

This creates:

```text
file.txt.sig
```

Verify the signature:

```bash
gpg --verify file.txt.sig file.txt
```

Sign and encrypt together:

```bash
gpg --sign --encrypt -r recipient@example.com file.txt
```

### Delete a Key

Delete a public key:

```bash
gpg --delete-keys recipient@example.com
```

Delete a private key:

```bash
gpg --delete-secret-keys hesam@example.com
```

Be careful: deleting keys can make encrypted data inaccessible.

---

## 10. SSH vs GPG

| Feature | SSH | GPG |
|---|---|---|
| Main purpose | Secure remote access | Encryption and signatures |
| Key pair | Yes | Yes |
| Public key | Server authentication / user authentication | Encryption / signature verification |
| Private key | Kept secret | Kept secret |
| File encryption | Not its main purpose | Yes |
| Digital signatures | Supported in SSH-related workflows | Yes |

## 11. Important Security Notes

- Never share private keys.
- Use a strong passphrase to protect private keys.
- Prefer Ed25519 for new SSH keys when supported.
- Avoid DSA and old SSH protocol versions.
- Verify SSH host keys before trusting them.
- Verify GPG fingerprints before trusting imported public keys.
- Keep private key backups secure and encrypted.
- Do not store passwords or secrets in plain-text files.
- Do not disable password authentication until key-based access has been tested and a recovery method is available.
- Use `sudo` instead of logging in directly as root when possible.
