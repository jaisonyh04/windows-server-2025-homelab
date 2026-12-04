### Purpose
Deploy an Ubuntu Server virtual machine on KVM/QEMU to host Zabbix and provide centralized infrastructure monitoring for `DC01`.
<img width="1343" height="1171" alt="KVM Monitoring Network Diagram" src="https://github.com/user-attachments/assets/0fa77ad6-7298-44ee-8e55-abc9503b3163" />

---
## 1 - Configure and Deploy the Virtual Machine

| Setting          | Value                     |
| ---------------- | ------------------------- |
| Name             | `zabbix01`                |
| Operating system | Ubuntu Server 26.04.1 LTS |
| Memory           | 2048 MiB                  |
| CPUs             | 2                         |
| Storage          | 60 GiB                    |
| Disk format      | QCOW2                     |
| Network          | `corp.test` (NAT)         |

---
## 2 - Language and Keyboard Configuration

1. Language: `English`.
2. Keyboard layout: `English (US)`.
3. Select **Done**.

---
## 3 - Installation Type

1. Select: **Ubuntu Server**.
2. Select **Done**.

---
## 4 - Network Configuration

1. Select  `enp1s0` → **Edit IPv4** → IPv4 Method: **Manual**.
2. Configure:

| Setting        | Value           |
| -------------- | --------------- |
| Subnet         | `10.10.10.0/24` |
| Address        | `10.10.10.20`   |
| Gateway        | `10.10.10.1`    |
| Name servers   | `10.10.10.10`   |
| Search domains | `corp.test`     |


<img width="1227" height="759" alt="Screenshot_20261203_191941" src="https://github.com/user-attachments/assets/d200d6a1-e167-4f28-b4a8-64a2b3c4cdef" />


3. Select **Save** → **Done**.

> [!NOTE]
> The static IP address is outside the libvirt DHCP allocation range (`10.10.10.100–10.10.10.200`), preventing conflicts with dynamically assigned addresses.

---
## 5 - Proxy Configuration

1. Leave the proxy address empty.
2. Select **Done**.

---
## 6 - Ubuntu Archive Mirror

1. Keep the default mirror.
2. Select **Done**.

---
## 7 - Storage Configuration

1. Select **Use an entire disk**.
2. Select the 60 GiB virtual disk.
3. Keep **Set up this disk as an LVM group** enabled.
4. Select **Done**.
5. Review the storage configuration.
6. Select **Done**.
7. Confirm the destructive action by selecting **Continue**.
<img width="1227" height="756" alt="Screenshot_20261203_192134" src="https://github.com/user-attachments/assets/22422deb-5da6-4d8f-95e3-925a6efc4663" />

---
## 8 - Profile Configuration

1. Your name: `jaison`.
2. Your server's name: `zabbix01`.
3. Username: `sysadmin`.
4. Password: `<ADM_PASSWORD>`.
5. Confirm the password.
6. Select **Done**.
<img width="1229" height="758" alt="Screenshot_20261203_192949" src="https://github.com/user-attachments/assets/ba5beb3c-680a-4b97-9ba3-55e90511d19e" />

---
## 9 - Upgrade to Ubuntu Pro

1. Select **Skip for now**.
2. Select **Continue**.

---
## 10 - SSH Configuration

1. Enable **Install OpenSSH server**.
2. Select **Done**.

> [!NOTE]
> SSH provides remote administration capabilities but is not required for Zabbix monitoring.

---
## 11 - Featured Server Snaps

1. Do not select any additional packages.
2. Select **Done**.

---
## 12 - Complete the Installation

1. Wait until the installation completes.
2. Select **Reboot Now**.
3. Remove the installation media if prompted.
4. Log in using the `sysadmin` account.
<img width="1275" height="766" alt="Screenshot_20261203_193644" src="https://github.com/user-attachments/assets/00a82796-d878-48ba-9004-8046c9aa1811" />

---
## 13 - Verify the Installation

### 13.1 - Verify System and Network Configuration

```bash
hostnamectl
ip -br address
ip route
resolvectl status enp1s0
```

### 13.2 - Verify Connectivity and DNS Resolution

```bash
ping -c 4 10.10.10.10
resolvectl query dc01.corp.test
resolvectl query ubuntu.com
```

### 13.3 - Update the System

```bash
sudo apt update
sudo apt upgrade
```

