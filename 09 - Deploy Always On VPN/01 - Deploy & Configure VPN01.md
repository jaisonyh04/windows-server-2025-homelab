### Purpose
Deploy `VPN01` to host the infrastructure required for Microsoft Always On VPN and provide secure remote access to the `corp.test` corporate network.

---
## 1. Configure and Deploy the Virtual Machine

| Hardware      | Configuration                                                |
| ------------- | ------------------------------------------------------------ |
| **Name**      | `VPN01`                                                      |
| **Chipset**   | Q35                                                          |
| **Firmware**  | UEFI / OVMF_CODE.secboot                                     |
| **vCPU**      | 4 vCPU / host-passthrough                                    |
| **RAM**       | 4096 MB                                                      |
| **Disk**      | VirtIO Block, 68 GB                                          |
| **Storage**   | CD-ROM device / SATA / virtio-win.iso                        |
| **Network 1** | VirtIO / Virtual network `vnet-corp`                         |
| **Network 2** | VirtIO / Virtual network `default`                           |
| **Video**     | QXL                                                          |
| **Display**   | SPICE                                                        |
| **TPM**       | No                                                           |
| **OS**        | Windows Server 2022 Standard Evaluation (Desktop Experience) |

> [!IMPORTANT]
> During Windows Server 2022 installation, if the disk or network adapter is not detected, select **Load driver** and browse the VirtIO driver ISO.
>
> - **VirtIO Block:** `viostor\2k22\amd64`
> - **VirtIO Network:** `NetKVM\2k22\amd64`

---
## 2. Install VirtIO Guest Tools

1. Open **File Explorer** → **This PC**.
2. Open the `virtio-win` CD drive.
3. Run `virtio-win-guest-tools.exe`.
4. Complete the installation.
5. Restart the server.

---
## 3. Rename the Server

1. Press `Win + I` → **Home** → **Rename**.
2. Type: `VPN01`.
3. Restart the server.

---
## 4. Verify Time Zone

1. Press `Win + I` → **Time & language** → **Date & time**.
2. Configure the appropriate time zone.
3. Verify that the system date and time are correct.

---
## 5. Update Windows

1. Press **Win** `+` **I** → Windows Update.
2. `Check for updates`.
3. Install all applicable updates and restart the Server if required.
4. Check for updates again to verify that no applicable updates remain pending.

---
## 6. Rename the Network Adapters

1. Open PowerShell and run:

```powershell
ipconfig /all
```

2. Identify both network adapters by comparing their Description and IPv4 Address.
3. Press `Win + R` → `ncpa.cpl`.
4. Right-click the adapter connected to `vnet-corp` → **Rename**.
5. Type: `Internal`.
6. Right-click the adapter connected to `default` → **Rename**.
7. Type: `External`.

> [!NOTE]
> The `default` virtual network simulates an external network from which corporate laptops will establish VPN connections.
>
> No public IP address or physical router port forwarding is required for this simulated environment.

---
## 7. Configure the Internal Network Adapter

1. Press `Win + R` → `ncpa.cpl`.
2. Right-click `Internal` → **Properties**.
3. Select **Internet Protocol Version 4 (TCP/IPv4)** → **Properties**.
4. Select **Use the following IP address**.
5. Configure:

```text
IP address: 10.10.10.40
Subnet mask: 255.255.255.0
Default gateway: Leave empty
Preferred DNS server: 10.10.10.10
Alternate DNS server: Leave empty
```

6. Select **OK** → **Close**.

---
## 8. Configure the External Network Adapter

1. Right-click `External` → **Properties**.
2. Select **Internet Protocol Version 4 (TCP/IPv4)** → **Properties**.
3. Select **Use the following IP address**.
4. Configure:

```text
IP address: 192.168.122.40
Subnet mask: 255.255.255.0
Default gateway: 192.168.122.1
Preferred DNS server: Leave empty
Alternate DNS server: Leave empty
```

5. Select **Advanced** → **DNS**.
6. Uncheck **Register this connection's addresses in DNS**.
7. Select **OK** → **OK** → **Close**.


> [!important]
> - Configure only one default gateway, on the External network adapter.
> - `VPN01` must use the Active Directory DNS server for domain name resolution. 
> - Disable DNS registration on the External adapter to prevent its IP address from being registered in the corporate DNS zone.

---
## 9. Verify Connectivity with the Domain

### DNS resolution
```powershell
Resolve-DnsName corp.test
```

### Validate DC discovery
```powershell
nltest /dsgetdc:corp.test
```

---
## 10. Join VPN01 to the Active Directory Domain

1. Open **Server Manager** → **Local Server**.
2. Click `WORKGROUP`.
3. Click **Change...**.
4. Under **Member of**, select **Domain**.
5. Enter `corp.test`.
6. Select **OK**.
7. Provide administrative credentials: 

```
Username: jaison-admin@corp.test
Password: <ADM_PASSWORD>
```

8. Expected: `Welcome to the corp.test domain`.
9. Restart.
10. Sign in using `jaison-admin@corp.test`.

---
## 11. Move VPN01 to the Servers OU

1. On `WIN11-01`, open **Active Directory Users and Computers**.
2. Navigate to **corp.test** → **Computers**.
3. Right-click `VPN01` → **Move**.
4. Navigate to **corp.test** → **Corp** → **Servers**.
5. Select **OK**.

---
## 12. Verification

### Verify Network Configuration

```powershell
Get-NetIPConfiguration
```

### Verify External Network Connectivity

```powershell
Test-NetConnection 192.168.122.1
```

### Verify Internal Network Connectivity

```powershell
Test-NetConnection 10.10.10.1
```

### Verify DNS Resolution

```powershell
Resolve-DnsName dc01.corp.test -Type A
Resolve-DnsName vpn01.corp.test -Type A
Resolve-DnsName _ldap._tcp.dc._msdcs.corp.test -Type SRV
```

Verify that:

- `dc01.corp.test` resolves to `10.10.10.10`.
- `vpn01.corp.test` resolves to `10.10.10.40`.
- Active Directory SRV records resolve successfully.
- The External IP address is not registered in the corporate DNS zone under `vpn01.corp.test`.

### Verify the secure channel with the domain

```powershell
Test-ComputerSecureChannel
```

Expected result:

```text
True
```

