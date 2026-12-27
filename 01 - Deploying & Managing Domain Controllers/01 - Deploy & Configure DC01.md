### Purpose
Prepare `DC01` for its future role as the primary Domain Controller. 
Assign a permanent IP address to `DC01`.

---
## 1. Configure and Deploy the Virtual Machine

| Hardware     | Configuration                                                |
| ------------ | ------------------------------------------------------------ |
| **Chipset**  | Q35                                                          |
| **Firmware** | UEFI / OVMF_CODE.secboot                                     |
| **vCPU**     | 4 vCPU/host-passthrough                                      |
| **RAM**      | 4096 MB                                                      |
| **Disk**     | VirtIO, 68 GB                                                |
| **Storage**  | Add Hardware/Storage/CDROM device/SATA/virtio-win.iso        |
| **Network**  | VirtIO / Virtual network `vnet-corp`                         |
| **Video**    | QXL                                                          |
| **Display**  | SPICE                                                        |
| **TPM**      | No                                                           |
| **OS**       | Windows Server 2025 Standard Evaluation (Desktop Experience) |

> [!important]
> During Windows Server 2025 installation, if the disk or network adapter is not detected, select **Load driver** and browse the VirtIO driver ISO.
> - **VirtIO Block:** `viostor\2k25\amd64`
> - **VirtIO Network:** `NetKVM\2k25\amd64`

---
## 2. Install VirtIO Guest Tools

1. Open **File Explorer** → `This PC`.
2. Open `CD Drive: virtio-win`.
3. Run `virtio-win-guest-tools.exe`.

---
## 3. Rename the Server

1. Press **Win `+` I** → **Home** → **Rename**.
2. Type: `DC01`.
3. Restart.
4. After restart, Press `Win + R` → `cmd`.
5. Enter: `hostname`.
6. Expected result: `DC01`.

---
## 4. Verify Time Zone

1. Press **Win** `+` **I** → Time & language → Date & time.
2. Check and set the time zone correctly.

---
## 5. Update Windows

1. Press **Win** `+` **I** → Windows Update.
2. `Check for updates`.
3. Install all applicable updates and restart the Server if required.
4. Check for updates again to verify that no applicable updates remain pending.

---
## 6. Verify Device Manager

1. Right-click **Start** → **Device Manager**.
2. Make sure there are no important devices marked with ⚠️ or `Unknown device`.

---
## 7. Configure the static IP address

1. Open: *Settings* → *Network & internet* → *Advanced network settings*.
2. Click **Ethernet** → **More adapter options** → **Edit**.
3. Select **Internet Protocol Version 4 (TCP/IPv4)** → **Properties**.
4. Select **Use the following IP address** and enter:

```
IP address: 10.10.10.10
Subnet mask: 255.255.255.0
Default gateway: 10.10.10.1
Preferred DNS server: 10.10.10.10
```

5. Click **OK** → **Close**.

<img width="1052" height="680" alt="image" src="https://github.com/user-attachments/assets/69982443-77f3-4d61-a0a6-edcdf1d8c444" />


> [!IMPORTANT]
> A Domain Controller requires a static IP address because all domain clients depend on it for DNS, authentication, and Active Directory services. If the IP address changes, clients may be unable to locate the Domain Controller, causing logon failures, Group Policy issues, and other domain service disruptions. A static IP ensures the server is always reachable at the same address.
> 
> In an Active Directory domain, **all computers in the domain, including the domain controller, must use Active Directory DNS**.

---
## 8. Verify Network Configuration

Run powershell as administrator:

```powershell
Get-NetIPConfiguration
```

Example output:

```powershell
InterfaceAlias       : Ethernet
InterfaceIndex       : 4
InterfaceDescription : Intel(R) 82574L Gigabit Network Connection
NetProfile.Name      : Network
IPv4Address          : 10.10.10.10
IPv6DefaultGateway   :
IPv4DefaultGateway   : 10.10.10.1
DNSServer            : 10.10.10.10
```

---
## 9. Verify Network Connectivity

```powershell
Test-NetConnection 1.1.1.1 -Port 443
```

Example output:

```powershell
ComputerName     : 1.1.1.1 
RemoteAddress    : 1.1.1.1                                         
RemotePort       : 443
InterfaceAlias   : vnet-corp
SourceAddress    : 10.10.10.10
TcpTestSucceeded : True
```







