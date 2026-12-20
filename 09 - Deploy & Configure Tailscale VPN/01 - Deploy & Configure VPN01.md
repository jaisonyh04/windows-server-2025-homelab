### Purpose
Deploy a dedicated Windows Server 2025 domain member server to function as a Tailscale subnet router, providing secure remote access to the `corp.test` corporate network.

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
> During Windows Server 2025 installation, if the disk or network adapter is not detected, select **Load driver** and browse the VirtIO driver ISO.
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
## 4 - Configure the Static IP Address

1. Press **Win** + **R** and enter `ncpa.cpl`.
2. Right-click **Ethernet** → **Properties**.
3. Select **Internet Protocol Version 4 (TCP/IPv4)** → **Properties**.
4. Select **Use the following IP address** and configure:

| Setting | Value |
| --- | --- |
| IP address | `10.10.10.30` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `10.10.10.1` |
| Preferred DNS server | `10.10.10.10` |
| Alternate DNS server | Blank |
5. Click **OK** → **Close**.

---
## 5 - Verify Time Zone and Update Windows

1. Open **Settings** → **Time & language** → **Date & time**.
2. Verify the date, time and time zone.
3. Navigate to **Settings** → **Windows Update**.
4. Click **Check for updates**.
5. Install all applicable updates and restart if required.

---
## 6 - Join VPN01 to the Active Directory Domain

### Verify Domain Connectivity

Open PowerShell as Administrator:

```powershell
Resolve-DnsName dc01.corp.test
nltest /dsgetdc:corp.test
```

Verify that `DC01` resolves to `10.10.10.10` and that the domain controller is successfully discovered.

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
## 7 - Move VPN01 to the Correct OU

1. On `DC01` or `WIN11-01`, open **Active Directory Users and Computers**.
2. Navigate to **corp.test** → **Computers**.
3. Right-click **VPN01** → **Move...**.
4. Select **corp.test** → **Corp** → **Servers**.
5. Click **OK**.
6. Open the properties of `VPN01` and configure the description:

```text
Tailscale VPN Subnet Router
```

---
## 8 - Verification

### Verify Network Configuration

On `VPN01`, open PowerShell as Administrator:

```powershell
Get-NetIPConfiguration
```

Expected configuration:

| Setting | Value |
| --- | --- |
| IPv4 address | `10.10.10.30` |
| Default gateway | `10.10.10.1` |
| DNS server | `10.10.10.10` |

### Verify Network Connectivity

```powershell
## Verify connectivity to the default gateway
Test-NetConnection 10.10.10.1

## Verify connectivity to the domain controller
Test-NetConnection dc01.corp.test -Port 389

## Verify connectivity to the Tailscale website
Test-NetConnection tailscale.com -Port 443
```


### Verify DNS Registration

```powershell
Resolve-DnsName vpn01.corp.test -Type A
```

Expected IPv4 address:

```text
10.10.10.30
```

### Verify Domain Membership

```powershell
Test-ComputerSecureChannel -Verbose
```

Expected result:

```text
True
```

### Verify Device Manager

1. Open **Device Manager**.
2. Verify that the VirtIO network adapter is detected.
3. Ensure there are no unknown devices or missing drivers.

---
## Key Concepts

### What Is Tailscale?

Tailscale is a mesh VPN solution built on WireGuard that provides encrypted connectivity between authorized devices across different networks.

### What Is a Tailnet?

A tailnet is a private network of devices and identities managed through Tailscale. Access is controlled through centralized network access policies.

### What Is a Subnet Router?

A subnet router provides access to devices on a private network without requiring the Tailscale client to be installed on every device.

VPN01 will advertise the `10.10.10.0/24` corporate subnet, allowing authorized remote devices to access internal resources such as Active Directory, DNS and SMB file shares.

### What Is NAT Traversal?

NAT traversal allows devices behind NAT routers to establish connections without requiring traditional inbound port forwarding. Tailscale attempts to establish direct encrypted connections and uses relay servers when direct connectivity is unavailable.

### What Is WireGuard?

WireGuard is a modern VPN protocol designed to provide secure and efficient encrypted network communication.

---
## References

- [Tailscale - Install Tailscale on Windows](https://tailscale.com/docs/install/windows)
- [Tailscale - Subnet Routers](https://tailscale.com/docs/features/subnet-routers)
- [Tailscale - Configure a Subnet Router](https://tailscale.com/docs/features/subnet-routers/how-to/setup?tab=windows)