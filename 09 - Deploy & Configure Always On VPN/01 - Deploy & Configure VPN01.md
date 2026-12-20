### Purpose
Deploy a dedicated Windows Server 2025 domain member server to host Routing and Remote Access Service (RRAS), Active Directory Certificate Services (AD CS), and Network Policy Server (NPS) for the Always On VPN infrastructure.

---
## 1 - Configure and Deploy the Virtual Machine

On the Arch Linux host, open **Virtual Machine Manager** and create a new virtual machine.

| Hardware     | Configuration                                                |
| ------------ | ------------------------------------------------------------ |
| **Name**     | VPN01                                                        |
| **Chipset**  | Q35                                                          |
| **Firmware** | UEFI / OVMF_CODE.secboot                                     |
| **vCPU**     | 2 vCPU / host-passthrough                                    |
| **RAM**      | 4096 MB                                                      |
| **Disk**     | VirtIO, 68 GB                                                |
| **Storage**  | SATA CDROM / virtio-win.iso                                  |
| **Network**  | VirtIO / Virtual network `vnet-corp`                         |
| **Video**    | QXL                                                          |
| **Display**  | SPICE                                                        |
| **TPM**      | No                                                           |
| **OS**       | Windows Server 2025 Standard Evaluation (Desktop Experience) |

> [!IMPORTANT]
> During installation, if the disk or network adapter is not detected, select **Load driver** and browse the VirtIO driver ISO.
> - **VirtIO Block:** `viostor\2k25\amd64`
> - **VirtIO Network:** `NetKVM\2k25\amd64`

---
## 2 - Install VirtIO Guest Tools

1. Open **File Explorer** → **This PC**.
2. Open the `virtio-win` CD drive.
3. Run `virtio-win-guest-tools.exe`.
4. Complete the installation and restart if required.

---
## 3 - Rename the Server

1. Open **Server Manager** → **Local Server**.
2. Click the current computer name.
3. Click **Change...**.
4. Enter `VPN01` under **Computer name**.
5. Click **OK** and restart the server.

---
## 4 - Add a Second Virtual Network Interface

On the Arch Linux host:

1. Shut down `VPN01`.
2. Open **Virtual Machine Manager**.
3. Right-click `VPN01` → **Open** → **Show virtual hardware details**.
4. Select **Add Hardware** → **Network**.
5. Configure the following settings:

| Setting | Value |
| --- | --- |
| Network source | Virtual network `default`: NAT |
| Device model | virtio |

6. Click **Finish**.
7. Start `VPN01`.

---
## 5 - Configure Network Interfaces

1. Press **Win** + **R** and enter `ncpa.cpl`.
2. Identify both network adapters using their MAC addresses or current IP configurations.
3. Rename the adapters:

| Virtual Network | Adapter Name |
| --- | --- |
| `vnet-corp` | Internal |
| `default` | External |

### Configure the Internal Interface

1. Right-click **Internal** → **Properties**.
2. Select **Internet Protocol Version 4 (TCP/IPv4)** → **Properties**.
3. Configure the following settings:

| Setting | Value |
| --- | --- |
| IP address | `10.10.10.30` |
| Subnet mask | `255.255.255.0` |
| Default gateway | Blank |
| Preferred DNS server | `10.10.10.10` |
| Alternate DNS server | Blank |

4. Click **OK** → **Close**.

### Configure the External Interface

1. Right-click **External** → **Properties**.
2. Select **Internet Protocol Version 4 (TCP/IPv4)** → **Properties**.
3. Configure the following settings:

| Setting | Value |
| --- | --- |
| IP address | `192.168.122.10` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `192.168.122.1` |
| Preferred DNS server | Blank |
| Alternate DNS server | Blank |

4. Click **Advanced...** → **DNS**.
5. Disable **Register this connection's addresses in DNS**.
6. Click **OK** → **OK** → **Close**.

---
## 6 - Verify Time Zone and Update Windows

1. Open **Settings** → **Time & language** → **Date & time**.
2. Verify the date, time and time zone.
3. Navigate to **Settings** → **Windows Update**.
4. Click **Check for updates**.
5. Install all applicable updates and restart if required.

---
## 7 - Join VPN01 to the Active Directory Domain

### Verify Domain Connectivity

Open PowerShell as Administrator:

```powershell
Resolve-DnsName dc01.corp.test
nltest /dsgetdc:corp.test
```

### Join the Domain

1. Open **Server Manager** → **Local Server**.
2. Click **Workgroup**.
3. Click **Change...**.
4. Under **Member of**, select **Domain**.
5. Enter `corp.test`.
6. Click **OK**.
7. Provide administrative credentials:

```text
Username: jaison-admin@corp.test
Password: <ADM_PASSWORD>
```

8. Expected message: `Welcome to the corp.test domain`.
9. Restart the server.
10. Sign in using `CORP\jaison-admin`.

---
## 8 - Move VPN01 to the Correct OU

1. On `DC01`, open **Active Directory Users and Computers**.
2. Navigate to **corp.test** → **Computers**.
3. Right-click **VPN01** → **Move...**.
4. Select **corp.test** → **Corp** → **Servers**.
5. Click **OK**.
6. Open the properties of `VPN01` and configure the description:

```text
Always On VPN Server - RRAS, AD CS and NPS
```

---
## 9 - Verification

### Verify Network Configuration

On `VPN01`, open PowerShell as Administrator:

```powershell
Get-NetIPConfiguration
```

Expected configuration:

| Setting | Internal | External |
| --- | --- | --- |
| IPv4 address | `10.10.10.30` | `192.168.122.10` |
| Default gateway | None | `192.168.122.1` |
| DNS server | `10.10.10.10` | None |

### Verify Network Connectivity
```powershell
Test-NetConnection dc01.corp.test -Port 389
Test-NetConnection 192.168.122.1
Test-NetConnection www.microsoft.com -Port 443
```

### Verify DNS Registration

```powershell
Resolve-DnsName vpn01.corp.test -Type A
```

Expected output:

```powershell
Name                                           Type   TTL   Section    IPAddress
----                                           ----   ---   -------    ---------
VPN01.corp.test                                A      1200  Question   192.168.122.10
VPN01.corp.test                                A      1200  Question   10.10.10.30
```

> [!NOTE]
> - Verify that the external IP address is not returned.
> - If an unwanted DNS record exists, remove only the incorrect A record from the `corp.test` forward lookup zone on `DC01`.

### Verify Domain Membership

```powershell
Test-ComputerSecureChannel -Verbose
```

Expected result:

```powershell
VERBOSE: Performing the operation "Test-ComputerSecureChannel" on target "VPN01".
True
VERBOSE: The secure channel between the local computer and the domain corp.test is in good condition.
```

### Verify Device Manager

1. Open **Device Manager**.
2. Verify that both network adapters are detected.
3. Ensure there are no unknown devices or missing drivers.