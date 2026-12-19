### Purpose
Automate the deployment of the SSTP VPN client configuration to domain-joined corporate laptops through Group Policy, allowing employees to establish remote VPN connections without manually configuring certificates, endpoint name resolution or VPN profiles.

### Prerequisites
- Complete [[01 - Install and Configure RRAS]].
- Complete [[02 - Configure VPN Authentication]].
- Have access to `C:\Certificates\vpn.corp.test.cer` on `DC01`.
- Ensure that `CORP\jsmith` is authorized for VPN access.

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

---
## 2. Prepare the Corporate Laptop

1. Follow the domain join procedure documented in [[05 - Join WIN11-01 to the Active Directory Domain]].
2. Use `CORP\jsmith` to authenticate the domain join.
3. Restart `WIN11-02`.
4. Sign in as `CORP\jsmith`.
5. On `DC01`, open *Server Manager* → *Tools* → *Active Directory Users and Computers*.
6. Navigate to `corp.test` → `Computers`.
7. Right-click `WIN11-02` → **Move...**.
8. Select `corp.test` → `Corp` → `Computers` → `Laptops`.

---
## 3. Deploy the VPN Certificate

1. On `DC01`, open *Server Manager* → *Tools* → *Group Policy Management*.
2. Expand Forest: `corp.test` → `Domains` → `corp.test `→ `Corp` → `Computers`.
3. Right-click `Laptops` → **Create a GPO in this domain, and Link it here...**.
4. Enter the following name: `VPN` → Click **OK**.
5. Right-click `VPN` → **Edit**.
6. In *Group Policy Management Editor*, navigate to: *Computer Configuration* → *Policies* → *Windows Settings* → *Security Settings* → *Public Key Policies*.
7. Right-click **Trusted Root Certification Authorities** → **Import...** → **Next**.
8. Browse to:

```
C:\Certificates\vpn.corp.test.cer
```

5. Click **Next**.
6. Verify that **Trusted Root Certification Authorities** is selected as the certificate store.
7. Click **Next** → **Finish**.
8. Verify that the certificate for `vpn.corp.test` appears in the policy.

> [!NOTE]
> Group Policy automatically distributes the public certificate to the Local Computer Trusted Root Certification Authorities store on domain-joined laptops.

---
## 4. Configure the VPN Deployment Startup Script

### Create the PowerShell script
1. On `DC01`, create the following folder: `C:\Scripts`
2. Open **Notepad** and enter the following script:

```powershell
# Configure VPN endpoint name resolution
$hostsPath = "$env:SystemRoot\System32\drivers\etc\hosts"
$vpnHost = "192.168.122.10    vpn.corp.test"

if (-not (Select-String -Path $hostsPath -Pattern '^\s*192\.168\.122\.10\s+vpn\.corp\.test\s*$' -Quiet)) {
    Add-Content -Path $hostsPath -Value "`r`n$vpnHost"
}

# Deploy the VPN connection
if (-not (Get-VpnConnection -Name "CORP VPN" -AllUserConnection -ErrorAction SilentlyContinue)) {
    Add-VpnConnection `
        -Name "CORP VPN" `
        -ServerAddress "vpn.corp.test" `
        -TunnelType Sstp `
        -AuthenticationMethod MSChapv2 `
        -EncryptionLevel Required `
        -UseWinlogonCredential `
        -AllUserConnection `
        -ErrorAction Stop
}
```

2. Save the file in `C:\Scripts` as: `Deploy-CorpVPN.ps1`.

### Script configuration

| Parameter                        | Purpose                                                       |
| -------------------------------- | ------------------------------------------------------------- |
| `-Name`                          | Defines the VPN connection name.                              |
| `-ServerAddress`                 | Specifies the VPN server endpoint.                            |
| `-TunnelType Sstp`               | Configures SSTP as the VPN protocol.                          |
| `-AuthenticationMethod MSChapv2` | Matches the RRAS authentication method.                       |
| `-EncryptionLevel Required`      | Requires encryption.                                          |
| `-UseWinlogonCredential`         | Uses the signed-in user's Windows credentials.                |
| `-AllUserConnection`             | Makes the VPN profile available to all users on the computer. |

> [!NOTE]
> The script checks whether the endpoint entry and VPN profile already exist before creating them, preventing duplicate configurations during subsequent startups. 
> It assumes there are no conflicting existing entries for `vpn.corp.test`.

### Assign the startup script
1. In *Group Policy Management*, right-click `VPN` → **Edit**.
2. Navigate to: *Computer Configuration* → *Policies* → *Windows Settings* → *Scripts (Startup/Shutdown)*.
3. Double-click *Startup*.
4. Select the *PowerShell Scripts* tab.
5. Click **Show Files...**.
6. Copy the complete destination folder path from the File Explorer address bar.
7. Open PowerShell as Administrator and copy the script into the GPO's startup scripts folder:

```powershell
Copy-Item -Path "C:\Scripts\Deploy-CorpVPN.ps1" `
    -Destination "<paste the Startup folder path here>"
```

8. Verify that `Deploy-CorpVPN.ps1` exists in the destination folder.
9. Close *File Explorer*.
10. Return to *Group Policy Management Editor* → **Startup** → **PowerShell Scripts** tab.
11. Click **Add...** → **Browse...**.
12. In the *File Explorer* window, press **Ctrl** + **L** and paste the previously copied folder path, press **Enter**.
13. Select `Deploy-CorpVPN.ps1`.
14. Click **Open** → **OK** → **Apply** → **OK**.

> [!important]
> The script must be stored in the GPO's SYSVOL folder. Do not assign the local `C:\Scripts\Deploy-CorpVPN.ps1` path, because the script executes on the client computer rather than on `DC01`.

> [!NOTE]
> Computer startup scripts execute under the Local System account, allowing the VPN configuration to be deployed without granting administrative permissions to domain users.

---
## 5. Apply Group Policy

1. On `WIN11-02`, open PowerShell as Administrator and run:

```powershell
gpupdate /force
```

2. Restart `WIN11-02` and sign in as `CORP\jsmith`.
3. Verify that the GPO has been applied by running the following command from an elevated PowerShell session:

```powershell
gpresult /scope computer /r
```

Expected output:

```
 Applied Group Policy Objects
    -----------------------------
        VPN
```

---
## 6. Verify the Automated VPN Deployment on WIN11-02

### Verify the VPN Certificate

1. Press **Win** `+` **R** → `certlm.msc`.
2. Navigate to **Trusted Root Certification Authorities** → **Certificates**.
3. Verify that the certificate for `vpn.corp.test` exists and matches the server certificate thumbprint.

### Verify VPN Endpoint Name Resolution

```powershell
Resolve-DnsName vpn.corp.test -Type A
```

Example output:

```powershell
Name                                           Type   TTL   Section    IPAddress
----                                           ----   ---   -------    ---------
vpn.corp.test                                  A      60384 Answer     192.168.122.10
                                                      4
```

### Verify the VPN Connection Profile

```powershell
Get-VpnConnection -Name "CORP VPN" -AllUserConnection
```

Example output:

```powershell
Name                  : CORP VPN
ServerAddress         : vpn.corp.test
AllUserConnection     : True
TunnelType            : Sstp
AuthenticationMethod  : {MsChapv2}
EncryptionLevel       : Required
UseWinlogonCredential : True
ConnectionStatus      : Disconnected
RememberCredential    : False
SplitTunneling        : False
```

> [!IMPORTANT]  
> Verify that all VPN configurations have been successfully deployed before moving the laptop to the external virtual network.

---
## 7. Simulate a Remote Corporate Laptop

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
> `WIN11-02` remains joined to `corp.test` and retains the VPN configuration previously deployed through Group Policy, simulating a corporate laptop used by an employee working remotely.

---
## 8. Verify VPN Endpoint Connectivity

On `WIN11-02`, open PowerShell:

```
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
## 9. Establish the VPN Connection

1. Open **Settings** → **Network & internet** → **VPN**.
2. Select **CORP VPN** → **Connect**.
3. Verify that the VPN connection displays **Connected**.
<img width="1276" height="766" alt="Screenshot_20261218_222639" src="https://github.com/user-attachments/assets/2e843766-3d07-4770-81de-418704cbbb59" />

> [!NOTE]
> The VPN client automatically uses the signed-in user's
> Windows domain credentials. If prompted, enter the
> authorized domain user's credentials (`jsmith`).

---
## 10. Verification

### Verify the VPN Connection

On `WIN11-02`, open PowerShell:

```powershell
Get-VpnConnection -Name "CORP VPN" -AllUserConnection
```

Example output:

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
SplitTunneling        : False
```

### Verify the Assigned VPN IP Address

```powershell
ipconfig /all
```

Verify the following network configuration:

|Setting|Expected value|
|---|---|
|Host Name|`WIN11-02`|
|Primary DNS Suffix|`corp.test`|
|Ethernet IPv4 address|`192.168.122.100–254`|
|Ethernet subnet mask|`255.255.255.0`|
|Ethernet default gateway|`192.168.122.1`|
|Ethernet DNS server|`192.168.122.1`|
|PPP adapter|`CORP VPN`|
|PPP IPv4 address|Within the `10.10.10.210–230` pool|
|PPP subnet mask|`255.255.255.255`|
|PPP default gateway|`0.0.0.0`|
|PPP DNS server|`10.10.10.10`|
### Verify the Connection on DC01

1. Open *Server Manager* → *Tools* → **Routing and Remote Access**.
2. Expand `DC01` → **Remote Access Clients**.
3. Verify that `CORP\jsmith` appears in the list of connected clients.
<img width="1277" height="765" alt="Screenshot_20261217_192205" src="https://github.com/user-attachments/assets/9c30f7ad-551c-42df-8f79-102a668065de" />

