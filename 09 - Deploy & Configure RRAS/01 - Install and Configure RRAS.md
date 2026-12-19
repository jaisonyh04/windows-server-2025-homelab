### Purpose
Install and configure Routing and Remote Access Service (RRAS) on `DC01` to provide secure remote access to the corporate network without modifying the existing `vnet-corp` virtual network configuration.

---
## 1. Add a Second Virtual Network Interface
On the Arch Linux host:

1. Shut down `DC01`.
2. Open *Virtual Machine Manager*.
3. Right-click `DC01` → **Open** → *Show virtual hardware details*.
4. Select Add Hardware → Network.
5. Configure the following settings:

| Setting        | Value                          |
| -------------- | ------------------------------ |
| Network source | Virtual network 'default': NAT |
| Device model   | virtio                         |
6. Click **Finish**.
7. Start `DC01`.

---
## 2. Configure Network Interfaces and Prevent Unwanted DNS Registration
Since `DC01` now has two network interfaces, prevent its external IP address from being registered in Active Directory DNS.

1. Press **Win** `+` **R** → `ncpa.cpl` (*Network Connections*).
2. Identify and rename the network adapters to `Internal` and `External`.
3. Right-click `External` → **Properties**.
4. Navigate to: *Internet Protocol Version 4 (TCP/IPv4)* → **Properties** → **Advanced...** → **DNS**.
5. Disable **Register this connection's addresses in DNS** → Click **OK**.
6. Configure `External` adapter:

| Setting         | External         |
| --------------- | ---------------- |
| IP address      | `192.168.122.10` |
| Subnet mask     | `255.255.255.0`  |
| Default gateway | Blank            |
| Preferred DNS   | `10.10.10.10`    |
7. Click **OK** → **Close**.
8. Configure `Internal` adapter:

| Setting         | Internal        |
| --------------- | --------------- |
| IP address      | `10.10.10.10`   |
| Subnet mask     | `255.255.255.0` |
| Default gateway | `10.10.10.1`    |
| Preferred DNS   | `10.10.10.10`   |

> [!important]
> Verify that the proposed external IP address is available before assigning it. 
> The existing internal network configuration remains unchanged.

---
## 3. Configure the DNS Server

1. Open *Server Manager* → *Tools* → *DNS*.
2. Right-click `DC01` → **Properties** → **Interfaces**.
3. Select **Only the following IP addresses**.
4. Ensure that only `10.10.10.10` is selected.
5. Click **OK**.
6. Expand *Forward Lookup Zones*.
7. Right-click `corp.test` → **Properties** → **Name Servers**.
8. Ensure that the name server contains only the internal IP address (`10.10.10.10`).
9. Repeat the verification for _msdcs.corp.test.
10. Remove any unwanted host records associated with the external IP address.

> [!NOTE]
> This prevents domain clients from resolving the Domain Controller to an unreachable network interface.

---
## 4. Install the Remote Access Role

1. Open *Server Manager* → *Manage* → *Add Roles and Features*.
2. Select **Role-based or feature-based installation**.
3. Select `DC01` from the server pool.
4. Under *Server Roles*, select **Remote Access**.
5. Continue to *Role Services*.
6. Select **DirectAccess and VPN (RAS)** → **Add Features**.
7. Complete the installation and click **Close**.

---
## 5. Configure Routing and Remote Access

1. Open *Server Manager* → *Tools* → *Routing and Remote Access*.
2. Right-click `DC01` → **Configure and Enable Routing and Remote Access**.
3. Click **Next**.
4. Select **Custom configuration**.
5. Select **VPN access**.
6. Click **Next** → **Finish**.
7. Click **Start service**.

> [!NOTE]
> Do not enable NAT or LAN routing. Only VPN access is required for this exercise.

---
## 6. Configure the VPN Address Pool

1. In *Routing and Remote Access*, right-click `DC01` → **Properties** → **IPv4**.
2. Select **Static address pool**.
3. Click **Add...**.
4. Configure the following range:

|Setting|Value|
|---|---|
|Start IP address|`10.10.10.210`|
|End IP address|`10.10.10.230`|
|Number of addresses|21|
5. Click **OK** → **Apply** → **OK**.

> [!NOTE]
> This address pool is outside the existing `vnet-corp` DHCP range, preventing overlapping address allocations, provided these addresses are not already statically assigned.

---
## 7. Configure VPN Protocols

1. Expand `DC01` in *Routing and Remote Access*.
2. Right-click **Ports** → **Properties**.
3. Select **WAN Miniport (SSTP)** → **Configure...**.
4. Enable Remote access connections (inbound only).
5. Disable *Demand-dial routing connections (inbound and outbound)*.
6. Set *Maximum ports* to `5`.
7. Click **OK** → **Yes** to restart `DC01` when prompted.
8. Sign in to `DC01` after the restart.

---
## 8. Restrict SMB Access on the External Interface

1. On `DC01`, open **Server Manager** → **Tools** → **Windows Defender Firewall with Advanced Security**.
2. Right-click **Inbound Rules** → **New Rule...**.
3. Select **Custom** → **Next**.
4. Select **All programs** → **Next**.
5. Configure the following protocol and port settings:

|Setting|Value|
|---|---|
|Protocol type|TCP|
|Local port|Specific Ports|
|Local port number|`445`|
|Remote port|All Ports|
6. Click **Next**.
7. Under **Scope**, configure:

| Setting                                             | Value              |
| --------------------------------------------------- | ------------------ |
| Which local IP addresses does this rule apply to ?  | These IP addresses |
| IP address                                          | `192.168.122.10`   |
| Which remote IP addresses does this rule apply to ? | Any IP address     |
8. Click **Next**.
9. Select **Block the connection** → **Next**.
10. Select all network profiles: **Domain**, **Private**, and **Public**.
11. Click **Next**.
12. Configure the rule name:

```
Block SMB on External Interface
```

13. Click **Finish**.

> [!NOTE]  
> This rule prevents direct SMB access through DC01's external IP address while preserving SMB access through the internal IP address and VPN connection.

---
## 9. Verify the Configuration

Open PowerShell as Administrator:

```powershell
Get-WindowsFeature RemoteAccess, DirectAccess-VPN
Get-Service RemoteAccess
```

Expected results:

```powershell
PS C:\WINDOWS\system32> Get-WindowsFeature RemoteAccess, DirectAccess-VPN

Display Name                                            Name                       Install State
------------                                            ----                       -------------
[X] Remote Access                                       RemoteAccess                   Installed
    [X] DirectAccess and VPN (RAS)                      DirectAccess-VPN               Installed


PS C:\WINDOWS\system32> Get-Service RemoteAccess

Status   Name               DisplayName
------   ----               -----------
Running  RemoteAccess       Routing and Remote Access
```

---
### Key Concepts
#### What Is a VPN?
A Virtual Private Network (VPN) establishes a secure connection over an untrusted network, allowing users to access private network resources remotely.

#### Types of VPNs
- **Remote Access VPN:** Connects individual users to a private network.
- **Site-to-Site VPN:** Connects two separate networks through a secure tunnel.

#### What Is RRAS?
Routing and Remote Access Service (RRAS) is a Windows Server service that provides network routing and remote access capabilities, including VPN connectivity.