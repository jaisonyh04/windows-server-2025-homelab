### Purpose
Configure SSH-based remote administration of Ubuntu Server virtual machines from the Arch Linux host without using the Virt-Manager console.

| Server     | IP address    | Username   |
| ---------- | ------------- | ---------- |
| `zabbix01` | `10.10.10.30` | `sysadmin` |
| `vpn01`    | `10.10.10.40` | `sysadmin` |

---
## 1 - Install and Configure OpenSSH Server

On each Ubuntu Server virtual machine, install OpenSSH Server:

```bash
sudo apt update
sudo apt install openssh-server
```

Enable and start the SSH socket:

```bash
sudo systemctl enable --now ssh.socket
```

Verify that SSH is listening on TCP port 22:

```bash
sudo ss -lntp 'sport = :22'
```

> [!NOTE]
> Ubuntu uses systemd socket activation for OpenSSH by default on recent releases. The SSH service can start automatically when an incoming connection is received.

---
## 2 - Install the OpenSSH Client

On the Arch Linux host, verify that the OpenSSH client is installed:

```bash
ssh -V
```

If OpenSSH is not installed:

```bash
sudo pacman -Syu openssh
```

---
## 3 - Establish an SSH Connection

### Connect to ZABBIX01

```bash
ssh sysadmin@10.10.10.30
```

### Connect to VPN01

```bash
ssh sysadmin@10.10.10.40
```

1. Verify the server's host key fingerprint before accepting it.
2. Enter the `sysadmin` account password.

To display the server's ED25519 host key fingerprint from its local console:

```bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

To terminate the SSH session:

```bash
exit
```

---
## 4 - Configure SSH Key-Based Authentication

On the Arch Linux host, generate a dedicated SSH key pair for homelab administration:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_homelab -C "homelab-administration"
```

Enter a secure passphrase when prompted.

Copy the public key to each server:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519_homelab.pub sysadmin@10.10.10.30
```

```bash
ssh-copy-id -i ~/.ssh/id_ed25519_homelab.pub sysadmin@10.10.10.40
```

---
## 5 - Configure SSH Host Aliases

On the Arch Linux host, open the SSH client configuration file:

```bash
nano ~/.ssh/config
```

Append the following configuration without removing existing entries:

```sshconfig
Host zabbix01
    HostName 10.10.10.30
    User sysadmin
    IdentityFile ~/.ssh/id_ed25519_homelab
    IdentitiesOnly yes

Host vpn01
    HostName 10.10.10.40
    User sysadmin
    IdentityFile ~/.ssh/id_ed25519_homelab
    IdentitiesOnly yes
```

Save and close the file.

Configure the appropriate file permissions:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/config
```

Connect using the configured aliases:

```bash
ssh zabbix01
```

```bash
ssh vpn01
```

---
## 6 - Verification

### Verify Remote System Identity

```bash
hostnamectl
whoami
ip -br address
```

Verify that the connection was established to the intended server using the `sysadmin` account.

---
## Key Concepts

### What Is SSH?
Secure Shell (SSH) is an encrypted network protocol used for remote administration, command execution and secure file transfers. It uses TCP port 22 by default.

### What Is OpenSSH?
OpenSSH is an implementation of the SSH protocol that provides client and server utilities for secure remote communication.

### What Is SSH Key-Based Authentication?
SSH key-based authentication uses a cryptographic key pair instead of relying on the remote account password.

| Key         | Purpose                                      |
| ----------- | -------------------------------------------- |
| Private key | Remains securely stored on the client        |
| Public key  | Installed on authorized remote servers       |

### What Is an SSH Host Key?
An SSH host key identifies the remote server and allows clients to verify its identity, helping prevent man-in-the-middle attacks.