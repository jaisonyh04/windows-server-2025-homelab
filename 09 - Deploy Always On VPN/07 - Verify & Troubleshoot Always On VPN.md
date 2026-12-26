### Purpose
Verify the Microsoft Always On VPN deployment by simulating a corporate laptop connected to an external network.

---
## 1. Prepare WIN11-02 for External Connectivity

1. On `WIN11-02`, sign in using an administrative account.
2. Press `Win + R` and enter `ncpa.cpl`.
3. Right-click `Ethernet` → **Properties**.
4. Select **Internet Protocol Version 4 (TCP/IPv4)** → **Properties**.
5. Configure:

| Setting | Value |
| --- | --- |
| Obtain an IP address automatically | Enabled |
| Obtain DNS server address automatically | Enabled |

6. Click **OK** → **Close**.
7. Shut down `WIN11-02`.

> [!note]
> The previously configured corporate DNS server (`10.10.10.10`) must be removed from the physical network adapter because it will not be directly accessible from the external network.
>
> Corporate DNS resolution will be provided through the VPN connection.

---
## 2. Connect WIN11-02 to the External Network

1. On the Arch Linux host, open **Virtual Machine Manager**.
2. Open `WIN11-02`.
3. Click **Show virtual hardware details**.
4. Select the existing network interface.
5. Configure:

| Setting | Value |
| --- | --- |
| Network source | Virtual network `default`: NAT |
| Device model | virtio |

6. Click **Apply**.
7. Start `WIN11-02`.

### External Network Configuration

| Component | Configuration |
| --- | --- |
| Virtual network | `default` |
| Network address | `192.168.122.0/24` |
| Default gateway | `192.168.122.1` |
| DNS server | `192.168.122.1` |
| IP assignment | DHCP |
| VPN endpoint | `192.168.122.40` |

> [!note]
> The default libvirt virtual network simulates an external network, such as an employee's home network.
>
> WIN11-02 must not have another network adapter connected to `vnet-corp`.

---
## 3. Verify External Network Connectivity

1. Sign in to `WIN11-02` using the previously cached administrative account.
2. Open PowerShell and run:

```powershell
Get-NetIPConfiguration
```

Verify that the physical network adapter has received an IP address within the `192.168.122.0/24` subnet, different from the static address assigned to `VPN01`.

### Verify External DNS Resolution

```powershell
Resolve-DnsName vpn.corp.test -Type A
```

Expected result:

```text
Name             Type  IPAddress
----             ----  ---------
vpn.corp.test    A     192.168.122.40
```

### Verify Corporate Network Isolation

```powershell
Test-NetConnection 10.10.10.10 -Port 445
```

Expected result:

```text
TcpTestSucceeded : False
```

> [!important]
> If DC01 is directly accessible without the VPN, investigate the virtual network isolation before proceeding.
>
> Corporate connectivity must be established through the VPN tunnel.

---
## 4. Establish the Always On VPN Connection

1. Sign out from the administrative account.
2. Sign in as `CORP\jsmith`.
3. Allow Windows to establish the VPN connection automatically.
4. Press `Win + I`.
5. Navigate to **Network & internet** → **VPN**.
6. Verify that `Corporate VPN` displays:

```text
Connected
```

> [!important]
> Do not manually click Connect during this test.
>
> The VPN connection must be established automatically without requesting user credentials or administrative privileges.

> [!note]
> The initial Windows sign-in uses cached domain credentials. After the user tunnel is established, corporate resources become accessible.
<img width="1275" height="765" alt="Screenshot_20261225_195301" src="https://github.com/user-attachments/assets/88b11dbb-4199-4937-87e7-c2e2df5f6445" />

---
## 5. Verification

### Verify the Assigned VPN IP Address

On `WIN11-02`, run:

```powershell
Get-NetIPAddress -InterfaceAlias "Corporate VPN" -AddressFamily IPv4
```

Verify that the assigned VPN IP address belongs to the configured RRAS address pool:

```text
10.10.10.210 - 10.10.10.230
```

### Verify Corporate DNS Resolution

```powershell
Resolve-DnsName dc01.corp.test -Type A
```

Expected result:

```text
Name             Type  IPAddress
----             ----  ---------
dc01.corp.test   A     10.10.10.10
```

### Verify Access to Corporate Resources

1. Open **File Explorer**.
2. Navigate to:

```text
\\DC01.corp.test\NETLOGON
```

3. Verify that the shared folder is accessible.

### Verify Split Tunneling

Run:

```powershell
Test-NetConnection dc01.corp.test -Port 445
```

Expected result:

```text
InterfaceAlias   : Corporate VPN
TcpTestSucceeded : True
```

Test Internet connectivity:

```powershell
Test-NetConnection www.microsoft.com -Port 443
```

> [!important]
> Verify that Internet traffic uses the physical network adapter instead of `Corporate VPN`.

> [!note]
> Corporate traffic is routed through the VPN, while ordinary Internet traffic continues to use the external network's default gateway.

### Verify the Active VPN Session on VPN01

1. On `VPN01`, open **Server Manager** → **Tools** → **Routing and Remote Access**.
2. Expand `VPN01`.
3. Select **Remote Access Clients**.
4. Verify that an active connection associated with `CORP\jsmith` is present.
<img width="1275" height="765" alt="Screenshot_20261225_200613" src="https://github.com/user-attachments/assets/1a264fbb-05e2-4866-a602-2d4bbd328b88" />

### Verify Successful NPS Authentication

1. On `VPN01`, open **Server Manager** → **Tools** → **Event Viewer**.
2. Navigate to **Windows Logs** → **Security**.
3. Click **Filter Current Log...**.
4. Under Event IDs, enter:

```text
6272
```

5. Click **OK**.
6. Open the event corresponding to the VPN connection.

Verify:

| Property | Expected Value |
| --- | --- |
| Event ID | `6272` |
| User | `CORP\jsmith` |
| Network Policy Name | `Corporate VPN Connections` |
| Authentication Type | EAP |
| EAP Type | Microsoft: Smart Card or other certificate |
| Network access | Granted |
<img width="1271" height="726" alt="Screenshot_20261225_200853" src="https://github.com/user-attachments/assets/a9ff91b3-bf5c-46af-82dc-b4931445b84e" />

### Verify Unauthorized User Access

1. Sign out from `WIN11-02` as `CORP\jsmith`.
2. Ensure that the previous VPN session has disconnected.
3. Sign in as `CORP\edavis`.
4. Open PowerShell and run:

```powershell
Test-NetConnection 10.10.10.10 -Port 445
```

Expected result:

```text
TcpTestSucceeded : False
```

Expected behavior:

| User | Automatic VPN | Corporate Resource Access |
| --- | --- | --- |
| `jsmith` | Connected | Granted |
| `edavis` | Not provisioned | Unavailable |

> [!note]
> Event ID 6273 is not necessarily generated for edavis because the user has neither a VPN profile nor a VPN user certificate. No authentication request is expected to reach NPS.
>
> This test validates the client-side deployment restrictions and resulting lack of corporate connectivity.

---
## 6. Troubleshoot Always On VPN

Perform this section only if the VPN connection fails or corporate resources remain inaccessible.

### Identify the VPN Connection Error

1. On `WIN11-02`, press `Win + R` → `eventvwr.msc`.
2. Navigate to **Windows Logs** → **Application**.
3. Click **Filter Current Log...**.
4. Configure:

| Setting | Value |
| --- | --- |
| Event sources | RasClient |
| Event ID | `20227` |

5. Click **OK**.
6. Open the most recent event corresponding to `Corporate VPN`.
7. Identify the VPN error code.

### Common VPN Errors

| Error Code | Description | Possible Cause |
| --- | --- | --- |
| `809` | VPN connection could not be established | Firewall or IKEv2 connectivity issue |
| `812` | VPN connection rejected | Authentication or network policy mismatch |
| `13801` | IKE authentication credentials are unacceptable | Server certificate validation issue |
| `13806` | A valid machine certificate could not be found | Missing or unsuitable machine certificate for the IKE exchange |
| `13868` | IKE policy matching failed | Incompatible IPsec cryptographic settings |

### Troubleshoot Certificate Revocation

If the VPN fails during certificate validation, verify that the externally published CRL is accessible.

On `WIN11-02`, open Microsoft Edge and navigate to:

```text
http://192.168.122.40/CertEnroll/CORP-Root-CA.crl
```

Verify that the CRL file can be downloaded.

Do not disable certificate revocation checking to bypass authentication problems.

### Troubleshoot NPS Authentication

1. On `VPN01`, open **Event Viewer**.
2. Navigate to **Windows Logs** → **Security**.
3. Click **Filter Current Log...**.
4. Enter:

```text
6272,6273,6274
```

5. Click **OK**.

| Event ID | Description |
| --- | --- |
| `6272` | Network access granted |
| `6273` | Network access denied |
| `6274` | Network access request discarded |

For unsuccessful authentication attempts, inspect the following event properties:

- User account
- Connection Request Policy Name
- Network Policy Name
- Authentication Type
- EAP Type
- Reason Code
- Reason

> [!note]
> If the VPN connection fails without generating an NPS authentication event, investigate the IKEv2 negotiation, firewall configuration, certificate validation, and auditing before modifying NPS policies.

### Troubleshoot Corporate Network Routing

If the VPN is connected but corporate resources are inaccessible, run:

```powershell
Get-NetRoute -DestinationPrefix "10.10.10.0/24"
```

Verify that the corporate network route is associated with `Corporate VPN`.

If access by IP address succeeds but access by hostname fails, investigate the VPN DNS configuration.

---
## Key Concepts

### Cached Domain Credentials
Allow previously authenticated domain users to sign in to a corporate computer when a domain controller is temporarily unavailable.

