### Purpose
Configure split tunneling through Group Policy to route corporate network traffic through the SSTP VPN tunnel while allowing Internet traffic to use the client's local network connection.

### Prerequisites
- Complete [[03 - Deploy VPN Client Configuration Through Group Policy]].
- Complete [[04 - Verify Remote Access to Domain Resources]].

---
## 1. Verify the Current VPN Configuration

On `WIN11-02`, connect to `CORP VPN` and run:

```powershell
Get-VpnConnection -Name "CORP VPN" -AllUserConnection
```

Expected results:

```powershell
ConnectionStatus : Connected
SplitTunneling   : False
```

Display the IPv4 routing table:

```powershell
route print -4
```

Verify that the VPN connection provides a preferred default route.

---
## 2. Update the VPN Deployment Script

1. On `DC01`, open **Notepad** as Administrator.
2. Open `C:\Scripts\Deploy-CorpVPN.ps1`.
3. Append the following configuration outside the existing VPN creation `if` block:

```powershell
# Enable split tunneling
Set-VpnConnection `
    -Name "CORP VPN" `
    -SplitTunneling $true `
    -AllUserConnection `
    -ErrorAction Stop

# Configure the corporate network route
$vpn = Get-VpnConnection -Name "CORP VPN" -AllUserConnection

if ($vpn.Routes.DestinationPrefix -notcontains "10.10.10.0/24") {
    Add-VpnConnectionRoute `
        -ConnectionName "CORP VPN" `
        -DestinationPrefix "10.10.10.0/24" `
        -AllUserConnection `
        -ErrorAction Stop
}
```

4. Save the script.

### Script Configuration

| Parameter | Purpose |
| --- | --- |
| `-SplitTunneling $true` | Enables split tunneling on the VPN profile. |
| `-DestinationPrefix` | Specifies the corporate network routed through the VPN. |
| `-AllUserConnection` | Targets the computer-level VPN profile. |
| `-ErrorAction Stop` | Terminates script execution if the command fails. |

> [!NOTE]
> The updated script configures both existing and newly deployed VPN profiles. The route existence check prevents duplicate route entries.

---
## 3. Update the VPN GPO Startup Script

1. On `DC01`, open **Server Manager** → **Tools** → **Group Policy Management**.
2. Expand **Forest: corp.test** → **Domains** → **corp.test** → **Corp** → **Computers** → **Laptops**.
3. Right-click **VPN** → **Edit**.
4. Navigate to **Computer Configuration** → **Policies** → **Windows Settings** → **Scripts (Startup/Shutdown)**.
5. Double-click **Startup**.
6. Select the **PowerShell Scripts** tab.
7. Click **Show Files...**.
8. Copy the complete destination folder path from the File Explorer address bar.
9. Open PowerShell as Administrator and run:

```powershell
Copy-Item -Path "C:\Scripts\Deploy-CorpVPN.ps1" `
    -Destination "<paste the Startup folder path here>" `
    -Force
```

10. Verify that the updated script exists in the destination folder.

> [!NOTE]
> The existing startup script assignment and GPO link to the `Laptops` OU remain unchanged. Computer startup scripts execute under the Local System account without requiring administrative privileges from domain users.

---
## 4. Apply the Updated VPN Configuration

### Return the Laptop to the Corporate Network

1. Disconnect `CORP VPN` on `WIN11-02`.
2. Shut down `WIN11-02`.
3. Open **Virtual Machine Manager** → **WIN11-02** → **Show virtual hardware details**.
4. Select the virtual network interface.
5. Change the network source to `Virtual network 'vnet-corp': NAT`.
6. Click **Apply**.
7. Start `WIN11-02`.

### Apply Group Policy

On `WIN11-02`, as an IT administrator:

1. Open PowerShell as Administrator and run:

```powershell
gpupdate /force
```

2. Restart `WIN11-02`.
3. Verify that the `VPN` GPO has been applied:

```powershell
gpresult /scope computer /r
```

4. Verify the updated VPN profile:

```powershell
Get-VpnConnection -Name "CORP VPN" -AllUserConnection
```

Expected results:

```powershell
AllUserConnection : True
ConnectionStatus  : Disconnected
SplitTunneling    : True
```

5. Verify the configured corporate network route:

```powershell
(Get-VpnConnection -Name "CORP VPN" -AllUserConnection).Routes
```

Verify that the destination prefix is `10.10.10.0/24`.

> [!NOTE]
> Returning the laptop to the corporate network simulates an employee bringing their laptop back to the office, allowing the updated startup script to execute with access to SYSVOL.

> [!IMPORTANT]
> Group Policy refresh alone does not execute computer startup scripts. Restart the workstation and verify that the updated configuration has been applied before moving the laptop to the external network.

---
## 5. Simulate a Remote Corporate Laptop

1. Shut down `WIN11-02`.
2. Open **Virtual Machine Manager** → **WIN11-02** → **Show virtual hardware details**.
3. Select the virtual network interface.
4. Change the network source to `Virtual network 'default': NAT`.
5. Click **Apply**.
6. Start `WIN11-02`.
7. Sign in as `CORP\jsmith`.
8. Open **Settings** → **Network & internet** → **VPN**.
9. Select **CORP VPN** → **Connect**.
10. Verify that the VPN connection displays **Connected**.

> [!NOTE]
> Employees are not required to configure split tunneling, modify network routes or perform administrative tasks. The VPN configuration is deployed centrally through Group Policy.

---
## 6. Verification

### Verify the VPN Connection

On `WIN11-02`, run:

```powershell
Get-VpnConnection -Name "CORP VPN" -AllUserConnection
```

Expected results:

```powershell
Name                  : CORP VPN
ServerAddress         : vpn.corp.test
AllUserConnection     : True
TunnelType            : Sstp
AuthenticationMethod  : {MsChapv2}
EncryptionLevel       : Required
UseWinlogonCredential : True
ConnectionStatus      : Connected
RememberCredential    : False
SplitTunneling        : True
```

### Verify the Routing Table

```powershell
Get-NetRoute -AddressFamily IPv4 |
    Where-Object {
        $_.DestinationPrefix -in @("0.0.0.0/0", "10.10.10.0/24")
    } |
    Format-Table DestinationPrefix, InterfaceAlias, NextHop, RouteMetric
```

Expected routes:

| Destination Prefix | Interface Alias | Next Hop |
| --- | --- | --- |
| `0.0.0.0/0` | Ethernet | `192.168.122.1` |
| `10.10.10.0/24` | CORP VPN | `0.0.0.0` |

Verify that no preferred IPv4 default route uses the VPN interface.

### Verify Corporate Network Connectivity

```powershell
Test-NetConnection 10.10.10.10 -Port 445
```

Expected results:

```powershell
InterfaceAlias   : CORP VPN
TcpTestSucceeded : True
```

### Verify Internet Connectivity

```powershell
Test-NetConnection 1.1.1.1 -Port 443
```

Expected results:

```powershell
InterfaceAlias   : Ethernet
TcpTestSucceeded : True
```

### Verify DNS Resolution and Domain Controller Discovery

```powershell
Resolve-DnsName DC01.corp.test -Type A
```

```powershell
Resolve-DnsName microsoft.com
```

```powershell
nltest /dsgetdc:corp.test /force
```

Verify that:

- `DC01.corp.test` resolves to `10.10.10.10`.
- External domain names resolve successfully.
- `DC01` is successfully discovered as a domain controller.

> [!NOTE]
> Split tunneling controls IP routing. It does not automatically configure separate DNS resolution policies for internal and external domain names.

### Verify External SMB Restrictions

```powershell
Test-NetConnection 192.168.122.10 -Port 445
```

Expected result:

```powershell
TcpTestSucceeded : False
```

### Verify Access to Domain Resources

On `WIN11-02`, while signed in as `CORP\jsmith` and connected to `CORP VPN`:

1. Open **File Explorer** → **This PC**.
2. Open the departmental mapped network drive `P:`.
3. Verify read/write access to the `SysAdmins` shared folder.
4. Navigate to `\\DC01.corp.test\HR`.
5. Verify that access is denied.
6. Open **Microsoft Edge** and verify Internet access.

### Expected Connectivity

| Destination | Interface | Expected Result |
| --- | --- | --- |
| `10.10.10.10:445` | CORP VPN | Accessible |
| `192.168.122.10:445` | Ethernet | Blocked |
| `192.168.122.10:443` | Ethernet | Accessible |
| `1.1.1.1:443` | Ethernet | Accessible |
| `\\DC01.corp.test\SysAdmins` | CORP VPN | Access granted |
| `\\DC01.corp.test\HR` | CORP VPN | Access denied |

### Current Network Topology

```text
                     WIN11-02
                  Windows 11 Pro
              Remote Corporate Laptop
                  Domain: corp.test
                User: CORP\jsmith
                  Split Tunneling
                         |
            +------------+------------+
            |                         |
      Corporate Traffic         Internet Traffic
       10.10.10.0/24               0.0.0.0/0
            |                         |
        CORP VPN                   Ethernet
     SSTP / TCP 443                   |
            |                         |
            |                  192.168.122.1
            |                   Local Gateway
            |                         |
          DC01                     Internet
    Windows Server 2025
 External: 192.168.122.10
 Internal: 10.10.10.10
            |
            +-- AD DS
            +-- DNS
            +-- SMB File Shares
            +-- RRAS
            |
         vnet-corp
       10.10.10.0/24
            |
         WIN11-01
 IT Administrator Workstation
```

---
## Key Concepts

### Full Tunneling

Full tunneling, also known as force tunneling, routes general network traffic through the VPN connection. It allows organizations to centralize network traffic inspection and security enforcement.

### Split Tunneling

Split tunneling routes selected network traffic through the VPN while allowing other traffic to use the client's local network connection.

It reduces VPN bandwidth consumption and can improve Internet performance but limits centralized inspection of traffic that bypasses the VPN.

### Routing Table

A routing table contains destination networks, next-hop addresses, network interfaces and metrics. The operating system uses this information to determine where network packets should be forwarded.

### Default Route

A default route specifies where network traffic is forwarded when no more specific route matches the destination address.

The IPv4 default route is represented by `0.0.0.0/0`.

### Longest Prefix Match

When multiple routes match a destination IP address, the operating system selects the most specific matching network prefix.

For example, traffic destined for `10.10.10.10` matches the corporate route `10.10.10.0/24` instead of the default route `0.0.0.0/0`.

### VPN Connection Routes

VPN connection routes are associated with a VPN profile and become active when the VPN connection is established. They allow administrators to specify which destination networks should be routed through the VPN tunnel.

---
## References

- [VPN routing decisions - Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/vpn/vpn-routing)
- [Set-VpnConnection - Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/vpnclient/set-vpnconnection)
- [Add-VpnConnectionRoute - Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/vpnclient/add-vpnconnectionroute)