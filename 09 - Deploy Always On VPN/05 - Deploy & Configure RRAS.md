### Purpose
Deploy and configure Routing and Remote Access Services (RRAS) on `VPN01`.

---
## 1. Install the Remote Access Server Role

1. On `VPN01`, open **Server Manager** → **Manage** → **Add Roles and Features**.
2. Select **Role-based or feature-based installation**.
3. Select `VPN01`.
4. Under **Server Roles**, select **Remote Access**.
5. Continue to **Role Services**.
6. Select **DirectAccess and VPN (RAS)**.
7. Click **Add Features**.
8. Click **Next** → **Install** → **Close**.

---
## 2. Configure and Enable Routing and Remote Access

1. In **Server Manager**, click the notification flag.
2. Click **Open the Getting Started Wizard**.
3. Select **Deploy VPN only**.
4. Right-click `VPN01` → **Configure and Enable Routing and Remote Access**.
5. Click **Next**.
6. Select **Custom configuration**.
7. Click **Next**.
8. Select **VPN access**.
9. Click **Next** → **Finish**.
10. Click **Start service** when prompted.

> [!note]
> Only VPN access is required. NAT, LAN routing, and DirectAccess are not configured as additional services.

---
## 3. Configure the VPN Address Pool

1. In **Routing and Remote Access**, right-click `VPN01` → **Properties**.
2. Navigate to **IPv4**.
3. Enable **Enable IPv4 Forwarding** if not already enabled.
4. Under **IPv4 address assignment**, select **Static address pool**.
5. Click **Add...**.
6. Configure:

| Setting | Value |
| --- | --- |
| Start IP address | `10.10.10.210` |
| End IP address | `10.10.10.230` |
| Number of addresses | `21` |

7. Click **OK**.
8. Under **Adapter**, select `Internal`.
9. Click **Apply** → **OK**.

### Address Allocation

| IP Address Range | Purpose |
| --- | --- |
| `10.10.10.1–99` | Gateway and static infrastructure addresses |
| `10.10.10.100–200` | DHCP clients |
| `10.10.10.210–230` | VPN address pool |

> [!note]
> The VPN address pool belongs to the corporate subnet but remains outside the DHCP range.
>
> Provided that these addresses are unused, this avoids IP address conflicts and removes the need to configure additional static routes on the corporate gateway.

---
## 4. Configure RADIUS Authentication and Accounting

1. In **Routing and Remote Access**, right-click `VPN01` → **Properties**.
2. Navigate to **Security**.
3. Click **Authentication Methods...**.
4. Enable **Extensible authentication protocol (EAP)**.
5. Disable the remaining password-based authentication methods.
6. Click **OK** → **Apply** → **OK**.

> [!note]
> Since NPS and RRAS are installed on VPN01, authentication and authorization are handled by the local NPS service through the existing Connection Request Policy and Network Policy.
>
> A separate RADIUS client configuration and shared secret are not required.

---
## 5. Configure the Supported VPN Protocols

1. In **Routing and Remote Access**, expand `VPN01`.
2. Right-click **Ports** → **Properties**.

### Configure IKEv2

1. Select **WAN Miniport (IKEv2)** → **Configure...**.
2. Configure:

| Setting | Value |
| --- | --- |
| Remote access connections (inbound only) | Enabled |
| Demand-dial routing connections (inbound and outbound) | Disabled |
| Maximum ports | `10` |

3. Click **OK**.

### Disable Unused VPN Protocols

1. Select **WAN Miniport (PPTP)** → **Configure...**.
2. Uncheck:

   - **Remote access connections (inbound only)**.
   - **Demand-dial routing connections (inbound and outbound)**.

3. Click **OK**.
4. Repeat the procedure for `L2TP` and `SSTP`.
5. Disable any other unused remote-access port types if present.
6. Click **OK**.

The final configuration should be:

| VPN Protocol | Remote Access |
| --- | --- |
| IKEv2 | Enabled |
| SSTP | Disabled |
| L2TP | Disabled |
| PPTP | Disabled |

> [!note]
> Disabling unused VPN protocols reduces the available attack surface.

---
## 6. Configure IKEv2 Cryptographic Settings

On `VPN01`, open PowerShell as administrator and run:

```powershell
Set-VpnServerConfiguration -TunnelType IKEv2 -CustomPolicy `
    -AuthenticationTransformConstants SHA256128 `
    -CipherTransformConstants AES128 `
    -DHGroup Group14 `
    -EncryptionMethod AES128 `
    -IntegrityCheckMethod SHA256 `
    -PFSGroup PFS2048 `
    -SALifeTimeSeconds 28800 `
    -MMSALifeTimeSeconds 86400 `
    -SADataSizeForRenegotiationKilobytes 1024000
```

| Setting | Value |
| --- | --- |
| Encryption algorithm | AES-128 |
| Integrity algorithm | SHA-256 |
| Diffie-Hellman group | Group 14 |
| Perfect Forward Secrecy | PFS2048 |
### Restart the Routing and Remote Access service
1. Open *Server Manager* → *Tools* → *Routing and Remote Access*.
2. Right-click `VPN01` → **All Tasks** → **Restart**.

---
## 7. Configure Windows Defender Firewall

1. Open **Server Manager** → **Tools** → **Windows Defender Firewall with Advanced Security**.
2. Navigate to **Inbound Rules**.
3. Review the existing RRAS and IPsec firewall rules.

Ensure that the following inbound traffic is permitted on the External network adapter:

| Protocol | Port or Protocol Number | Purpose |
| --- | --- | --- |
| UDP | `500` | IKE negotiation |
| UDP | `4500` | IPsec NAT Traversal |
| ESP | IP protocol `50` | Native IPsec traffic |

### Configure the Firewall Rules

Reuse the existing inbound rules when available.

For each applicable rule:

1. Double-click the rule.
2. Navigate to **Scope**.
3. Under **Local IP address**, select **These IP addresses** → **Add...**.
4. Enter `192.168.122.40`.
5. Under **Remote IP address**, select **These IP addresses** → **Add...**.
6. Enter `192.168.122.0/24`.
7. Click **Apply** → **OK**.

If the required rules do not exist, create inbound allow rules for UDP ports `500,4500` and IP protocol `50` with the same address scope.

Ensure that broader VPN-specific rules do not bypass the configured restrictions.

> [!important]
> Do not expose RADIUS ports 1812 and 1813 to the external network.
>
> Preserve the existing HTTP firewall rule used for certificate and CRL publication.

---
## 8. Configure External DNS Resolution

Configure the DNS service of the `default` libvirt virtual network to resolve the VPN endpoint.

On the Arch Linux host, run the following command if the DNS record does not already exist:

```bash
sudo virsh net-update default add dns-host \
  "<host ip='192.168.122.40'><hostname>vpn.corp.test</hostname></host>" \
  --live --config
```

This creates the following DNS record:

| Hostname | IP Address |
| --- | --- |
| `vpn.corp.test` | `192.168.122.40` |

> [!note]
> The DNS service of the default virtual network simulates external DNS resolution.
>
> No additional DNS server or manual hosts file configuration is required.

---
## 9. Verification

### Verify the Remote Access Service

On `VPN01`, open PowerShell as administrator and run:

```powershell
Get-Service RemoteAccess
```

Expected result:

```text
Status   Name           DisplayName
------   ----           -----------
Running  RemoteAccess   Routing and Remote Access
```

### Verify IKEv2 Listening Ports

```powershell
Get-NetUDPEndpoint -LocalPort 500,4500 |
    Format-Table LocalAddress, LocalPort, OwningProcess
```

Verify that UDP ports `500` and `4500` are listening.

### Verify IKEv2 Cryptographic Settings

```powershell
Get-VpnServerConfiguration | Format-List *
```

Verify that the IKEv2 cryptographic settings match the configuration established in Step 6.

### Verify External DNS Resolution

```powershell
Resolve-DnsName vpn.corp.test -Type A -Server 192.168.122.1
```

Expected result:

```text
Name            Type  Section  IPAddress
----            ----  -------  ---------
vpn.corp.test   A     Answer   192.168.122.40
```

> [!note]
> WIN11-02 must remain connected to the corporate network until the Always On VPN profile is centrally deployed.
>
> Actual VPN connectivity, RADIUS authentication, address assignment, network isolation, and authorization will be verified in subsequent labs.

---
## Key Concepts

### Routing and Remote Access Services (RRAS)
A Windows Server service that provides routing and remote-access VPN capabilities, allowing remote users to securely access corporate network resources.

### Internet Key Exchange Version 2 (IKEv2)
A protocol that negotiates, establishes, and maintains IPsec security associations between a VPN client and server.

### Internet Protocol Security (IPsec)
A suite of protocols that protects IP communications through encryption, authentication, and integrity verification.

