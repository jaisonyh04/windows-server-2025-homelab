### Purpose
Deploy and configure `WIN11-02` to simulate a domain-joined corporate laptop accessing internal domain resources remotely through an SSTP VPN connection to `DC01`.

### Lab Environment

| Component                              | Configuration            |
| -------------------------------------- | ------------------------ |
| VPN client                             | `WIN11-02`               |
| Virtual network (initial provisioning) | `vnet-corp` (NAT)        |
| Virtual network (remote access)        | `default` (NAT)          |
| Domain membership                      | `corp.test`              |
| Computer OU                            | `Corp/Computers/Laptops` |
| Domain user                            | `CORP\jsmith`            |

### Prerequisites
- Complete [[01 - Install and Configure RRAS]].
- Complete [[02 - Configure VPN Authentication]].
- Have access to the exported `vpn.corp.test.cer` certificate.
- Have an authorized Active Directory user account for VPN authentication.

---
## 1. Configure and Deploy the Virtual Machine WIN11-02

| Hardware     | Configuration                                           |
| ------------ | ------------------------------------------------------- |
| **Chipset**  | Q35                                                     |
| **Firmware** | UEFI / OVMF_CODE.secboot                                |
| **CPU**      | 2 vCPU / host-passthrough                               |
| **RAM**      | 4096 MB                                                 |
| **Disk**     | VirtIO, 64 GB                                           |
| **Storage**  | Add Hardware/Storage/CDROM device/SATA/`virtio-win.iso` |
| **Network**  | VirtIO / Virtual network `vnet-corp`: NAT               |
| **Video**    | QXL                                                     |
| **Display**  | SPICE                                                   |
| **TPM**      | Emulated / CRB / 2.0                                    |
| **OS**       | Windows 11 Pro                                          |
- Complete the Windows 11 installation, install the VirtIO guest drivers, and configure a local administrative account.

---
## 2. Join WIN11-02 to the Active Directory Domain

1. Configure the preferred DNS server as `10.10.10.10`.
2. Follow the domain join procedure documented in [[05 - Join WIN11-01 to the Active Directory Domain]], using `CORP\jsmith` to authenticate the domain join.
3. Restart `WIN11-02`.
4. Sign in as `CORP\jsmith`.
5. On `DC01`, open **Server Manager** → **Tools** → **Active Directory Users and Computers**.
6. Navigate to `corp.test` → `Computers`.
7. Right-click `WIN11-02` → **Move...**.
8. Select `corp.test` → `Corp` → `Computers` → `Laptops`.
9. On `WIN11-02`, Open PowerShell and run:

```
gpupdate /force
```

9. Open **File Explorer** → **This PC** and verify that the `SysAdmins` shared folder is available.

> [!NOTE]
> The initial domain sign-in allows Windows to cache the user's domain logon information, enabling subsequent sign-ins when the domain controller is unavailable.

---
## 3. Transfer the VPN Certificate

1. On `DC01`, copy `vpn.corp.test.cer` to the `SysAdmins` shared folder.
2. On `WIN11-02`, while signed in as `CORP\jsmith`, open **File Explorer** → **This PC** → **P:**.
3. Copy `vpn.corp.test.cer` to `C:\`.
4. Copying to `C:\` may require administrative approval.

> [!NOTE]
> The VPN certificate must be available locally before moving `WIN11-02` to the external virtual network.

---
## 4. Simulate a Remote Corporate Laptop

1. Sign out and sign in using `.\jaison` (the local administrative account).
2. Configure the Ethernet adapter to obtain its IP address and DNS server addresses automatically.
3. Shut down `WIN11-02`.
4. Open *Virtual Machine Manager* → `WIN11-02` → *Show virtual hardware details*.
5. Select the *Virtual Network Interface*.
6. Change the network source to `Virtual network 'default': NAT`.
7. Click **Apply**.
8. Start `WIN11-02`.
9. Sign in as `CORP\jsmith` using the cached domain credentials.

> [!NOTE]
> `WIN11-02` remains joined to `corp.test` but is now connected to an external network, simulating an employee working remotely.

---
## 5. Configure VPN Endpoint Name Resolution

1. Open **Notepad** as Administrator.
2. Specify local administrative credentials when prompted (`.\jaison`).
3. Select **File** → **Open**.
4. Navigate to:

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
## 6. Import the VPN Certificate

1. Open **Start** → `certlm.msc` → **Run as administrator**.
2. Provide the local administrator's credentials when prompted (`.\jaison`).
3. Expand Trusted Root Certification Authorities.
4. Right-click *Certificates* → **All Tasks** → **Import...**.
5. Click **Next**.
6. Browse to `C:\`.
7. Select `vpn.corp.test.cer` → **Next**.
8. Select *Place all certificates in the following store*.
9. Verify that **Trusted Root Certification Authorities** is selected.
10. Click **Next** → **Finish**.
11. Verify that the imported certificate matches the certificate created on `DC01`, including its thumbprint.

> [!NOTE]
> This allows `WIN11-02` to trust the self-signed certificate presented by the SSTP VPN server.

---
## 7. Configure the VPN Connection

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
## 8. Configure VPN Authentication Settings

1. Press **Win** `+` **R** → `ncpa.cpl`.
2. Right-click **CORP VPN** → **Properties** → **Security**.
3. Configure the following settings:

| Setting                                                                   | Value                                              |
| ------------------------------------------------------------------------- | -------------------------------------------------- |
| Type of VPN                                                               | Secure Socket Tunneling Protocol (SSTP)            |
| Data encryption                                                           | Require encryption (disconnect if server declines) |
| Authentication                                                            | Allow these protocols                              |
| Microsoft CHAP Version 2 (MS-CHAP v2)                                     | Enabled                                            |
| Other authentication protocols                                            | Disabled                                           |
| Automatically use my Windows logon name and password (and domain, if any) | Enabled                                            |
4. Click **OK**.

> [!NOTE]
> These settings match the authentication protocol configured on `DC01` in [[02 - Configure VPN Authentication]]. Windows supports native SSTP connections with MS-CHAP v2 authentication.

---
## 9. Establish the VPN Connection

1. Open **Settings** → **Network & internet** → **VPN**.
2. Select **CORP VPN** → **Connect**.
3. Verify that the VPN connection displays **Connected**.

> [!NOTE]
> The VPN client automatically uses the signed-in user's
> Windows domain credentials. If prompted, enter the
> authorized domain user's credentials.

---
## 10. Verification

### Verify the VPN Connection

On `WIN11-02`, open PowerShell:

```powershell
Get-VpnConnection -Name "CORP VPN"
```

Example output:

```powershell
Name                  : CORP VPN
ServerAddress         : vpn.corp.test
AllUserConnection     : False
Guid                  : {458824F7-46EF-495D-A97E-27130E0B0552}
TunnelType            : Sstp
AuthenticationMethod  : {MsChapv2}
EncryptionLevel       : Required
L2tpIPsecAuth         :
UseWinlogonCredential : True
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

   Host Name . . . . . . . . . . . . : WIN11-02
   Primary Dns Suffix  . . . . . . . : corp.test
   Node Type . . . . . . . . . . . . : Hybrid
   IP Routing Enabled. . . . . . . . : No
   WINS Proxy Enabled. . . . . . . . : No
   DNS Suffix Search List. . . . . . : corp.test

Ethernet adapter Ethernet:

   Connection-specific DNS Suffix  . :
   Description . . . . . . . . . . . : Red Hat VirtIO Ethernet Adapter
   Physical Address. . . . . . . . . : 52-54-00-7B-CE-B9
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes
   Link-local IPv6 Address . . . . . : fe80::a0d7:9f37:fcb2:cdc5%4(Preferred)
   IPv4 Address. . . . . . . . . . . : 192.168.122.92(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Lease Obtained. . . . . . . . . . : Thursday, December 17, 2026 10:03:09 PM
   Lease Expires . . . . . . . . . . : Thursday, December 17, 2026 11:33:08 PM
   Default Gateway . . . . . . . . . : 192.168.122.1
   DHCP Server . . . . . . . . . . . : 192.168.122.1
   DHCPv6 IAID . . . . . . . . . . . : 106058752
   DHCPv6 Client DUID. . . . . . . . : 00-01-00-01-32-B6-7C-A6-52-54-00-7B-CE-B9
   DNS Servers . . . . . . . . . . . : 192.168.122.1
   NetBIOS over Tcpip. . . . . . . . : Enabled

PPP adapter CORP VPN:

   Connection-specific DNS Suffix  . :
   Description . . . . . . . . . . . : CORP VPN
   Physical Address. . . . . . . . . :
   DHCP Enabled. . . . . . . . . . . : No
   Autoconfiguration Enabled . . . . : Yes
   IPv4 Address. . . . . . . . . . . : 10.10.10.213(Preferred)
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
                    WIN11-02
                 Windows 11 Pro
              Remote Corporate Laptop
              Domain: corp.test
              User: CORP\jsmith
             Ethernet: 192.168.122.92
              PPP VPN: 10.10.10.213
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
              Domain: corp.test
```

---
## References

- [Connect to a VPN in Windows - Microsoft Support](https://support.microsoft.com/en-us/windows/connect-to-a-vpn-in-windows-3d29aeb1-f497-f6b7-7633-115722c1009c?utm_source=chatgpt.com)
- [Add-VpnConnection - Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/vpnclient/add-vpnconnection?utm_source=chatgpt.com)
- [VPN authentication options - Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/vpn/vpn-authentication?utm_source=chatgpt.com)
