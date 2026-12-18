### Purpose
Deploy and configure a Windows 11 VPN client to establish a secure SSTP connection to `DC01` using Active Directory credentials from outside the corporate network.

### Lab Environment

|Component|Configuration|
|---|---|
|VPN client|`REMOTE-01`|
|Operating system|Windows 11 Pro|
|Virtual network|`default` (NAT)|
|Network address|`192.168.122.0/24`|
|Domain membership|Workgroup|
|VPN server|`DC01`|
|VPN endpoint|`vpn.corp.test`|
|VPN server external IP|`192.168.122.10`|
|VPN protocol|SSTP|
|Authentication|MS-CHAP v2|
|VPN address pool|`10.10.10.210–10.10.10.230`|

### Prerequisites
- Complete [[01 - Install and Configure RRAS]].
- Complete [[02 - Configure VPN Authentication]].
- Have access to the exported `vpn.corp.test.cer` certificate.
- Have an authorized Active Directory user account for VPN authentication.

---
## 1. Configure and Deploy the Virtual Machine REMOTE-01

| Hardware     | Configuration                                           |
| ------------ | ------------------------------------------------------- |
| **Chipset**  | Q35                                                     |
| **Firmware** | UEFI / OVMF_CODE.secboot                                |
| **CPU**      | 2 vCPU / host-passthrough                               |
| **RAM**      | 4096 MB                                                 |
| **Disk**     | VirtIO, 64 GB                                           |
| **Storage**  | Add Hardware/Storage/CDROM device/SATA/`virtio-win.iso` |
| **Network**  | VirtIO / Virtual network `default`: NAT                 |
| **Video**    | QXL                                                     |
| **Display**  | SPICE                                                   |
| **TPM**      | Emulated / CRB / 2.0                                    |
| **OS**       | Windows 11 Pro                                          |
- Complete the Windows 11 installation, install the VirtIO guest drivers, and configure a local administrative account.
- Do not join `REMOTE-01` to the `corp.test` domain.

---
## 2. Verify the network configuration

1. On `REMOTE-01`, open powershell as administrator and run:

```powershell
ipconfig /all
```

> [!NOTE]
> The workstation should receive an IPv4 address within `192.168.122.0/24` and use `192.168.122.1` as its default gateway.

---
## 3. Configure VPN Endpoint Name Resolution

Since `REMOTE-01` is outside the corporate network, configure local hostname resolution using the Windows hosts file.

1. Open **Notepad** as Administrator.
2. Select **File** → **Open**.
3. Navigate to:

```
C:\Windows\System32\drivers\etc
```

4. Change the file type to **All files (****_._****)**.
5. Open the `hosts` file.
6. Add the following entry:

```
192.168.122.10    vpn.corp.test
```

7. Save and close the file.

8. Verify name resolution and TCP connectivity:

```powershell
Test-NetConnection vpn.corp.test -Port 443
```

Expected results:

```
ComputerName     : vpn.corp.test
RemoteAddress    : 192.168.122.10
RemotePort       : 443
TcpTestSucceeded : True
```

---
## 4. Import the VPN Certificate

> [!NOTE]
> The preconfigured Samba share on the Arch Linux host is accessible from both `DC01` and `REMOTE-01` and is used
> to transfer the `vpn.corp.test.cer` certificate between the VMs.

1. Press **Win** `+` **R** → `certlm.msc`.
2. Expand Trusted Root Certification Authorities.
3. Right-click *Certificates* → **All Tasks** → **Import...**.
4. Click **Next**.
5. Browse to `vpn.corp.test.cer`.
6. Select *Place all certificates in the following store*.
7. Verify that **Trusted Root Certification Authorities** is selected.
8. Click **Next** → **Finish**.
9. Verify that the imported certificate matches the certificate created on `DC01`, including its thumbprint.

> [!NOTE]
> This allows REMOTE-01 to trust the self-signed certificate presented by the SSTP VPN server.

---
## 5. Configure the VPN Connection

1. Open **Settings** → **Network & internet** → **VPN**.
2. Click **Add VPN**.
3. Configure the following settings:

|Setting|Value|
|---|---|
|VPN provider|Windows (built-in)|
|Connection name|`CORP VPN`|
|Server name or address|`vpn.corp.test`|
|VPN type|Secure Socket Tunneling Protocol (SSTP)|
|Type of sign-in info|User name and password|
|User name|Leave blank|
|Password|Leave blank|
|Remember my sign-in info|Disabled|
4. Click **Save**.

---
## 6. Configure VPN Authentication Settings

1. Press **Win** `+` **R** → `ncpa.cpl`.
2. Right-click **CORP VPN** → **Properties** → **Security**.
3. Configure the following settings:

|Setting|Value|
|---|---|
|Type of VPN|Secure Socket Tunneling Protocol (SSTP)|
|Data encryption|Require encryption (disconnect if server declines)|
|Authentication|Allow these protocols|
|Microsoft CHAP Version 2 (MS-CHAP v2)|Enabled|
|Other authentication protocols|Disabled|

4. Ensure that **Automatically use my Windows logon name and password (and domain, if any)** is `disabled`.
5. Click **OK**.

> [!NOTE]
> These settings match the authentication protocol configured on `DC01` in [[02 - Configure VPN Authentication]]. Windows supports native SSTP connections with MS-CHAP v2 authentication.

---
## 7. Establish the VPN Connection

1. Open **Settings** → **Network & internet** → **VPN**.
2. Select **CORP VPN** → **Connect**.
3. Enter the credentials of the authorized domain user configured in [[02 - Configure VPN Authentication]].

|Setting|Value|
|---|---|
|User name|`CORP\username`|
|Password|Domain user password|
4. Click **OK**.
5. Verify that the VPN connection displays **Connected**.
<img width="1277" height="766" alt="Screenshot_20261217_191222" src="https://github.com/user-attachments/assets/4fd0b780-2780-47b3-bbf0-cab280c5353f" />

---
## 8. Verification

### Verify the VPN Connection

On `REMOTE-01`, open PowerShell:

```powershell
Get-VpnConnection -Name "CORP VPN"
```

Example output:

```powershell
ServerAddress         : vpn.corp.test
AllUserConnection     : False
Guid                  : {9CC947AF-A13A-44B9-8FCE-1846B49EA451}
TunnelType            : Sstp
AuthenticationMethod  : {MsChapv2}
EncryptionLevel       : Required
L2tpIPsecAuth         :
UseWinlogonCredential : False
EapConfigXmlStream    :
ConnectionStatus      : Connected
RememberCredential    : False
SplitTunneling        : False
DnsSuffix             :
IdleDisconnectSeconds : 0
```

### Verify the Assigned VPN IP Address

```powershell
ipconfig /all
```

Example output:

```powershell
Windows IP Configuration

   Host Name . . . . . . . . . . . . : REMOTE-01
   Primary Dns Suffix  . . . . . . . :
   Node Type . . . . . . . . . . . . : Hybrid
   IP Routing Enabled. . . . . . . . : No
   WINS Proxy Enabled. . . . . . . . : No

Ethernet adapter Ethernet:

   Connection-specific DNS Suffix  . :
   Description . . . . . . . . . . . : Red Hat VirtIO Ethernet Adapter
   Physical Address. . . . . . . . . : 52-54-00-CE-B2-29
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes
   Link-local IPv6 Address . . . . . : fe80::767a:f52c:ff2:cc2e%9(Preferred)
   IPv4 Address. . . . . . . . . . . : 192.168.122.236(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Lease Obtained. . . . . . . . . . : Thursday, December 17, 2026 6:06:28 PM
   Lease Expires . . . . . . . . . . : Thursday, December 17, 2026 8:04:14 PM
   Default Gateway . . . . . . . . . : 192.168.122.1
   DHCP Server . . . . . . . . . . . : 192.168.122.1
   DHCPv6 IAID . . . . . . . . . . . : 106058752
   DHCPv6 Client DUID. . . . . . . . : 00-01-00-01-32-B6-4D-2A-52-54-00-CE-B2-29
   DNS Servers . . . . . . . . . . . : 192.168.122.1
   NetBIOS over Tcpip. . . . . . . . : Enabled

PPP adapter CORP VPN:

   Connection-specific DNS Suffix  . :
   Description . . . . . . . . . . . : CORP VPN
   Physical Address. . . . . . . . . :
   DHCP Enabled. . . . . . . . . . . : No
   Autoconfiguration Enabled . . . . : Yes
   IPv4 Address. . . . . . . . . . . : 10.10.10.211(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.255.255
   Default Gateway . . . . . . . . . : 0.0.0.0
   DNS Servers . . . . . . . . . . . : 10.10.10.10
   NetBIOS over Tcpip. . . . . . . . : Enabled
```

> [!NOTE]
> Verify that the `CORP VPN` PPP adapter has received an IPv4 address from the configured VPN address pool.

### Verify the Connection on DC01

1. Open *Server Manager* → *Tools* → **Routing and Remote Access**.
2. Expand `DC01` → **Remote Access Clients**.
3. Verify that the authenticated domain user appears in the list of connected clients.
<img width="1277" height="765" alt="Screenshot_20261217_192205" src="https://github.com/user-attachments/assets/9c30f7ad-551c-42df-8f79-102a668065de" />

---
## Current network topology

```
                    REMOTE-01
                 Windows 11 Pro
             Ethernet: 192.168.122.236
              PPP VPN: 10.10.10.211
                         │
                         │
                  default (NAT)
                 192.168.122.0/24
                         │
                         │
                SSTP VPN Tunnel
                  TLS / TCP 443
                         │
                         │
                       DC01
               Windows Server 2025
              External: 192.168.122.10
              Internal: 10.10.10.10
                         │
                         ├── AD DS
                         ├── DNS
                         ├── SMB File Shares
                         └── RRAS
                         │
                         │
                  vnet-corp (NAT)
                  10.10.10.0/24
                         │
                         │
                     WIN11-01
                  Windows 11 Pro
             IT Administrator Workstation
```

---
## References

- [Connect to a VPN in Windows - Microsoft Support](https://support.microsoft.com/en-us/windows/connect-to-a-vpn-in-windows-3d29aeb1-f497-f6b7-7633-115722c1009c?utm_source=chatgpt.com)
- [Add-VpnConnection - Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/vpnclient/add-vpnconnection?utm_source=chatgpt.com)
- [VPN authentication options - Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/vpn/vpn-authentication?utm_source=chatgpt.com)
