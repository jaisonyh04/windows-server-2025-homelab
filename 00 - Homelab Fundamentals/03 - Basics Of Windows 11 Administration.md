### Purpose
Practice common IT tasks when setting up a Windows 11 computer with Powershell commands.

---
## 1. Setting up Windows 11 Virtual Machine with KVM / QEMU / libvirt.

1. On the Arch Linux host, open **Virtual Machine Manager**.
2. Create a new virtual machine.

Configure:

| Hardware     | Configuration                                           |
| ------------ | ------------------------------------------------------- |
| **Chipset**  | Q35                                                     |
| **Firmware** | UEFI / OVMF_CODE.secboot                                |
| **CPU**      | 4 vCPU / host-passthrough                               |
| **RAM**      | 4096 MB                                                 |
| **Disk**     | VirtIO, 68 GB                                           |
| **Storage**  | Add Hardware/Storage/CDROM device/SATA/`virtio-win.iso` |
| **Network**  | VirtIO / Virtual network `vnet-corp`                    |
| **Video**    | QXL                                                     |
| **Display**  | SPICE                                                   |
| **TPM**      | Emulated / CRB / 2.0                                    |
| **OS**       | Windows 11 Pro                                          |

3. Install Windows 11 Pro using the Windows installation ISO.
4. Create a local administrative account.
5. Complete the Windows installation.
6. Sign in using the local administrative account.

> [!important]
> During Windows installation, if the disk or network adapter is not detected, select **Load driver** and browse the VirtIO driver ISO.
> - **VirtIO Block:** `viostor\w11\amd64`
> - **VirtIO Network:** `NetKVM\w11\amd64`

---
## 2. Setting up a hostname

### Using the GUI

1. Open **File Explorer**.
2. Right-click **This PC** → **Properties**.
3. Click **Rename this PC**.
4. Enter `<PC_NAME>`.
5. Click **Next** → **Restart now**.

### Verification

Open Command Prompt and run:

```cmd
hostname
```

Expected result:

```text
<PC_NAME>
```

### Using PowerShell

1. Open Windows PowerShell as Administrator and run:

```powershell
Rename-Computer -NewName "<PC_NAME>" -Restart
```

3. After the restart, verify the computer name:

```cmd
hostname
```

Expected result:

```text
<PC_NAME>
```

---
## 3. Setting up a Static IPv4 Address

### Identify the Current Network Configuration

Open Command Prompt and run:

```cmd
ipconfig /all
```

>Identify the Ethernet adapter, IPv4 address, subnet mask, default gateway and DNS servers.

### Using the GUI

1. Open: *Settings* (**Win** `+` **I**) → *Network & internet* → *Advanced network settings*.
2. Click **Ethernet** → **More adapter options** → **Edit**.
3. Select **Internet Protocol Version 4 (TCP/IPv4)** → **Properties**.
4. Select **Use the following IP address** and enter:

| Setting              | Value               |
| -------------------- | ------------------- |
| IP address           | `<IP_ADDRESS>`      |
| Subnet mask          | `<SUBNET_MASK>`     |
| Default gateway      | `<DEFAULT_GATEWAY>` |
| Preferred DNS server | `<DNS_SERVER>`      |

5. Click **OK** → **Close**.

> [!important]
> Verify that the target IP address is available before assigning it.


### Verification

```cmd
ipconfig /all
```

Verify that the static IPv4 address has been applied and DHCP is disabled.

### Restore DHCP

1. Open: *Settings* (**Win** `+` **I**) → *Network & internet* → *Advanced network settings*.
2. Click **Ethernet** → **More adapter options** → **Edit**.
3. Select **Internet Protocol Version 4 (TCP/IPv4)** → **Properties**.
4. Select **Obtain an IP address automatically**.
5. Select **Obtain DNS server address automatically**.
6. Click **OK** → **Close**.

### Using the Command Line

Open Windows PowerShell as Administrator.

Identify the network interface name:

```powershell
Get-NetAdapter
```

Configure the static IPv4 address:

```powershell
netsh interface ipv4 set address name="<Ethernet>" source=static address=<IP_ADDRESS> mask=<SUBNET_MASK> gateway=<DEFAULT_GATEWAY>
```

> [!note]
> Replace `<Ethernet>`, `<IP_ADDRESS>`, `<SUBNET_MASK>` and `<DEFAULT_GATEWAY>` with their respectives values.
>
> This command configures the IPv4 address, subnet mask and default gateway, but not the DNS server.

### Verification

```cmd
ipconfig /all
```

---
## 4. Join a Computer to the Active Directory Domain

### Configure DNS Server

1. Open: *Settings* (**Win** `+` **I**) → *Network & internet* → *Advanced network settings*.
2. Click **Ethernet** → **More adapter options** → **Edit**.
3. Select **Internet Protocol Version 4 (TCP/IPv4)** → **Properties**.
4. Select **Use the following DNS server addresses** and enter:

```
Preferred DNS server: <DNS_SERVER>
```

5. Click **OK** → **Close**.

### Join a Computer to the Active Directory Domain Using the GUI

1. Open **File Explorer**.
2. Right-click **This PC** → **Properties**.
3. Click **Domain or workgroup** → **Change...**.
4. Under **Member of**, select **Domain**.
5. Enter the domain name.
6. Click **OK**.
7. Enter authorized domain credentials.
8. Click **OK**.
9. Expected result: `Welcome to the corp.test domain`.
10. Restart the PC.

### Verification

1. At the Windows sign-in screen, select **Other user**.
2. Sign in with a domain account.
3. Verify that the domain account can successfully sign in.

### Join a Computer to the Active Directory Domain Using PowerShell

1. Open Windows PowerShell as Administrator and run:

```powershell
Add-Computer -DomainName "<YOURDOMAIN.COM>" -Credential "<YOURDOMAIN\ADMIN>" -Restart
```

2. Enter a domain account password when prompted.

---
## 5. Remove a Computer from the Active Directory Domain

1. Open **File Explorer**.
2. Right-click **This PC** → **Properties**.
3. Click **Domain or workgroup** → **Change...**.
4. Under *Member of*, select *Workgroup*.
5. Enter: `WORKGROUP`.
6. Click **OK** → **OK**.
7. Enter authorized domain credentials.
8. Expected result: `Welcome to the WORKGROUP workgroup`.
9. Restart the PC.

---
## 7. Adding Local User Accounts

1. Press **Start** and enter *Edit local users and groups* (`Win` **+** `R`→`lusrmgr.msc`).
2. Select **Users**.
3. Right-click an empty area → **New User...**.

Configure:

| Setting                                 | Value                |
| --------------------------------------- | -------------------- |
| User name                               | `<USERNAME>`         |
| Full name                               | `<FULL_USERNAME>`    |
| Password                                | Set a password       |
| Confirm password                        | Confirm the password |
| User must change password at next logon | Disabled             |
| User cannot change password             | Enabled              |
| Password never expires                  | Enabled              |

5. Click **Create** → **Close**.

---
## 8. Manage Local Security Group Membership

### Add the User to the Local Administrators Group

1. Press **Start** and enter *Edit local users and groups* (`Win` **+** `R`→`lusrmgr.msc`).
2. Select **Groups**.
3. Double-click **Administrators**.
4. Click **Add...**.
5. Click **Locations...**.
6. Select `<PC_NAME>` → **OK**.
7. Enter `<USERNAME>`.
8. Click **Check Names**.
9. Click **OK** → **Apply** → **OK**.

### Add the User to the Remote Desktop Users Group

1. Press **Start** and enter *Edit local users and groups* (`Win` **+** `R`→`lusrmgr.msc`).
2. Select **Groups**.
3. Double-click **Remote Desktop Users**.
4. Click **Add...**.
5. Click **Locations...**.
6. Select `<PC_NAME>` → **OK**.
7. Enter `<USERNAME>`.
8. Click **Check Names**.
9. Click **OK** → **Apply** → **OK**.

### Verification

1. Select **Users**.
2. Double-click `<USERNAME>` → **Member Of**.
3. Verify that the target user is listed as a member of both groups.

---
## Key Concepts

### Hostname
A name used to identify a computer.

### Static IP Address
An IP address manually assigned to a network interface.

### DHCP
A protocol used to automatically assign network configuration to devices.

### Domain Membership
Allows a computer to participate in an Active Directory domain and use centralized authentication.

### Workgroup
An environment where computers operate without centralized domain membership.

### Local User Account
A user account stored and managed on an individual computer.

### Local Security Groups
Groups used to assign permissions and privileges on an individual computer.

### Administrators
A built-in local security group that grants administrative privileges.

### Remote Desktop Users
A built-in local security group used to authorize Remote Desktop access, subject to Remote Desktop configuration and applicable security policies.

---
