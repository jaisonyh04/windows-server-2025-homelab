### Purpose
Deploy and configure Network Policy Server (NPS) on `VPN01`.
Restrict VPN access to authorized members of `GG_VPN_Users` using certificate-based authentication (EAP-TLS).

---
## 1. Install Network Policy and Access Services

1. On `VPN01`, open **Server Manager** → **Manage** → **Add Roles and Features**.
2. Select **Role-based or feature-based installation**.
3. Select `VPN01`.
4. Under **Server Roles**, select **Network Policy and Access Services**.
5. Click **Add Features**.
6. Continue through the installation wizard.
7. Click **Install** → **Close**.

---
## 2. Register NPS in Active Directory

1. Open **Server Manager** → **Tools** → **Network Policy Server**.
2. Right-click **NPS (Local)** → **Register server in Active Directory**.
3. Click **OK**.
4. Click **OK** again to confirm the registration.

### Verify Active Directory Registration

1. On `DC01`, open **Active Directory Users and Computers**.
2. Navigate to **corp.test** → **Users**.
3. Double-click `RAS and IAS Servers`.
4. Navigate to **Members**.
5. Verify that `VPN01` is listed.

> [!note]
> Registering NPS in Active Directory adds the server to the built-in RAS and IAS Servers security group, allowing NPS to read the network access properties of domain user accounts.
>


---
## 3. Verify the NPS Server Certificate

1. On `VPN01`, press `Win + R` → `certlm.msc`.
2. Navigate to **Personal** → **Certificates**.
3. Open the certificate issued using the `NPS Server Authentication` template.
4. Verify the following properties:

| Property | Expected Value |
| --- | --- |
| Issued to | `vpn01.corp.test` |
| Issued by | `CORP-Root-CA` |
| Certificate Template | NPS Server Authentication |
| Enhanced Key Usage | Server Authentication |
| Subject Alternative Name | DNS Name=`vpn01.corp.test` |
| Private Key | Present |
| Certificate Status | Valid |

5. Under **General**, verify that the following message appears:

```text
You have a private key that corresponds to this certificate.
```

6. Navigate to **Certification Path**.
7. Verify that the certificate status is:

```text
This certificate is OK.
```

---
## 4. Configure VPN01 as a RADIUS Client

1. Open **Server Manager** → **Tools** → **Network Policy Server**.
2. Expand **RADIUS Clients and Servers**.
3. Right-click **RADIUS Clients** → **New**.
4. Configure:

| Setting | Value |
| --- | --- |
| Enable this RADIUS client | Enabled |
| Friendly name | `VPN01-RRAS` |
| Address (IP or DNS) | `127.0.0.1` |
| Shared secret | Generate |

5. Click **Generate**.
6. Store the generated shared secret securely.
7. Click **OK**.


> [!note]
> NPS and RRAS are hosted on VPN01. The loopback address is used for local RADIUS communication without requiring a separate NPS server.

---
## 5. Configure NPS Listening Ports

1. In **Network Policy Server**, right-click **NPS (Local)** → **Properties**.
2. Navigate to **Ports**.
3. Configure:

| Setting | Value |
| --- | --- |
| Authentication | `127.0.0.1:1812` |
| Accounting | `127.0.0.1:1813` |

4. Click **Apply** → **OK**.
5. Press `Win + R` → `services.msc`.
6. Right-click **Network Policy Server** → **Restart**.

> [!note]
> UDP 1812 is the standard RADIUS authentication port.
>
> UDP 1813 is the standard RADIUS accounting port.
>
> Binding these ports to the loopback address prevents NPS from listening for RADIUS requests on the Internal and External network adapters.

---
## 6. Configure NPS as a RADIUS Server

1. Open **Network Policy Server**.
2. Select **NPS (Local)**.
3. Under **Standard Configuration**, select **RADIUS server for Dial-Up or VPN Connections**.
4. Click **Configure VPN or Dial-Up**.

### Select Connection Type

Configure:

| Setting | Value |
| --- | --- |
| Connection type | Virtual Private Network (VPN) Connections |
| Name | `Corporate VPN Connections` |

Click **Next**.

### Specify Dial-Up or VPN Server

1. Verify that `VPN01-RRAS` is listed under RADIUS clients.
2. Click **Next**.

### Configure Authentication Methods

1. Uncheck **Microsoft Encrypted Authentication version 2 (MS-CHAP-v2)**.
2. Uncheck any other password-based authentication methods.
3. Enable **Extensible Authentication Protocol (EAP)**.
4. Select:

```text
Microsoft: Smart Card or other certificate
```

5. Click **Configure...**.
6. Under **Certificate issued to**, select `vpn01.corp.test`.
7. Verify that the certificate was issued by `CORP-Root-CA`.
8. Click **OK** → **Next**.

> [!note]
> Microsoft: Smart Card or other certificate is the Windows EAP-TLS authentication method.
>
> WIN11-02 will authenticate using the user certificate automatically enrolled through Group Policy.

### Specify User Groups

1. Click **Add...**.
2. Enter `GG_VPN_Users`.
3. Click **Check Names** → **OK**.
4. Click **Next**.

### Specify IP Filters

1. Leave the default configuration.
2. Click **Next**.

### Specify Encryption Settings

1. Retain the default settings.
2. Click **Next**.

### Specify a Realm Name

1. Leave the realm name blank.
2. Click **Next**.

### Complete the Configuration

1. Review the configuration.
2. Click **Finish**.

---
## 7. Configure the Connection Request Policy

1. In **Network Policy Server**, expand **Policies** → **Connection Request Policies**.
2. Double-click `Corporate VPN Connections`.
3. Navigate to **Overview**.
4. Verify that the policy is enabled.
5. Navigate to **Conditions**.
6. Verify that the following condition exists:

| Condition | Value |
| --- | --- |
| NAS Port Type | Virtual (VPN) |

7. Click **Add...**.
8. Select **Client Friendly Name** → **Add...**.
9. Enter:

```text
VPN01-RRAS
```

10. Click **OK**.
11. Navigate to **Settings** → **Authentication**.
12. Verify that **Authenticate requests on this server** is selected.
13. Click **Apply** → **OK**.

### Configure Policy Processing Order

1. Right-click `Corporate VPN Connections`.
2. Select **Move Up** until it is the first policy in the processing order.
3. If `Use Windows authentication for all users` exists, right-click it → **Disable**.

> [!note]
> VPN01 is a dedicated NPS server for VPN authentication in this homelab.
>
> Disabling the generic connection request policy prevents unrelated RADIUS requests from being processed through the default policy.

---
## 8. Configure the VPN Network Policy

1. Navigate to **Policies** → **Network Policies**.
2. Double-click `Corporate VPN Connections`.

### Overview

Configure:

| Setting | Value |
| --- | --- |
| Policy enabled | Enabled |
| Access Permission | Grant access |
| Ignore user account dial-in properties | Enabled |

> [!note]
> Ignoring user account dial-in properties centralizes VPN authorization through the NPS Network Policy instead of requiring individual configuration of Active Directory user accounts.

### Conditions

Verify that the following conditions exist:

| Condition | Value |
| --- | --- |
| Windows Groups | `CORP\GG_VPN_Users` |
| NAS Port Type | Virtual (VPN) |

Add the RADIUS client condition:

1. Click **Add...**.
2. Select **Client Friendly Name** → **Add...**.
3. Enter `VPN01-RRAS`.
4. Click **OK**.

### Constraints

1. Navigate to **Constraints** → **Authentication Methods**.
2. Verify that the only configured EAP type is:

```text
Microsoft: Smart Card or other certificate
```

3. Remove any other EAP types if present.
4. Uncheck all less secure authentication methods, including:

   - Microsoft Encrypted Authentication version 2 (MS-CHAP-v2).
   - Microsoft Encrypted Authentication (MS-CHAP).
   - Encrypted Authentication (CHAP).
   - Unencrypted Authentication (PAP, SPAP).

5. Select **Microsoft: Smart Card or other certificate** → **Edit...**.
6. Verify that the selected certificate is issued to `vpn01.corp.test` by `CORP-Root-CA`.
7. Click **OK**.
8. Click **Apply** → **OK**.

### Configure Policy Processing Order

1. Right-click `Corporate VPN Connections`.
2. Select **Move Up** until it is the first Network Policy.
3. Verify that no other enabled Network Policy grants VPN access to unauthorized users.

> [!important]
> NPS processes Network Policies in order.
>
> Users who do not satisfy the conditions of an access-granting policy must not be granted access through another policy.

---
## 9. Enable NPS Auditing

1. On `DC01`, open **Group Policy Management**.
2. Navigate to **Forest: corp.test** → **Domains** → **corp.test** → **Corp**.
3. Right-click `Servers` → **Create a GPO in this domain, and Link it here...**.
4. Type:

```text
NPS Auditing
```

5. Click **OK**.
6. Right-click `NPS Auditing` → **Edit**.
7. Navigate to **Computer Configuration** → **Policies** → **Windows Settings** → **Security Settings** → **Advanced Audit Policy Configuration** → **Audit Policies** → **Logon/Logoff**.
8. Double-click **Audit Network Policy Server**.
9. Configure:

| Setting | Value |
| --- | --- |
| Configure the following audit events | Enabled |
| Success | Enabled |
| Failure | Enabled |

10. Click **Apply** → **OK**.
11. Close the Group Policy Management Editor.

### Configure Security Filtering

1. Select `NPS Auditing`.
2. Navigate to **Scope** → **Security Filtering**.
3. Remove `Authenticated Users`.
4. Click **Add...** → **Object Types...**.
5. Enable **Computers** → **OK**.
6. Enter `VPN01`.
7. Click **Check Names** → **OK**.

### Apply the Group Policy

On `VPN01`, open PowerShell as administrator and run:

```powershell
gpupdate /force
```

> [!note]
> NPS auditing records successful and unsuccessful network access requests in the Windows Security event log.
>
> The GPO is linked to the Servers OU but restricted to VPN01 through security filtering.

---
## 10. Verification

### Verify the NPS Role

On `VPN01`, open PowerShell as administrator and run:

```powershell
Get-WindowsFeature NPAS
```

Expected result:

```text
Display Name                         Name   Install State
------------                         ----   -------------
Network Policy and Access Services   NPAS   Installed
```

### Verify the NPS Service

```powershell
Get-Service IAS
```

Expected result:

```text
Status   Name   DisplayName
------   ----   -----------
Running  IAS    Network Policy Server
```

### Verify RADIUS Listening Ports

```powershell
Get-NetUDPEndpoint -LocalPort 1812,1813 |
    Format-Table LocalAddress, LocalPort, OwningProcess
```

Expected result:

```text
LocalAddress LocalPort
------------ ---------
127.0.0.1         1812
127.0.0.1         1813
```

Verify that NPS is not listening on the following addresses:

- `0.0.0.0`
- `::`
- `10.10.10.40`
- `192.168.122.40`

> [!NOTE]
> If unexpected addresses appear, review the NPS listening port configuration and restart the IAS service.

### Verify the RADIUS Client

1. Open **Network Policy Server**.
2. Navigate to **RADIUS Clients and Servers** → **RADIUS Clients**.
3. Double-click `VPN01-RRAS`.
4. Verify:

| Setting | Expected Value |
| --- | --- |
| Friendly name | `VPN01-RRAS` |
| Address | `127.0.0.1` |
| Enabled | Yes |
| Shared secret | Configured |

### Verify the Connection Request Policy

Navigate to **Policies** → **Connection Request Policies**.

Verify:

| Setting | Expected Value |
| --- | --- |
| Policy name | Corporate VPN Connections |
| Processing order | First |
| Enabled | Yes |
| Authentication | Local NPS server |
| RADIUS client | VPN01-RRAS |

> [!NOTE]
> ### How this policy works
> 
> NPS processes incoming RADIUS requests matching both conditions:
> 
> - The connection is a VPN connection.
> - The request originates from the registered RADIUS client `VPN01-RRAS`.
> 
> The Network Policy then determines whether the user is authorized and satisfies the EAP-TLS authentication requirements.

### Verify the Network Policy

Navigate to **Policies** → **Network Policies**.

Verify:

| Setting                                | Expected Value            |
| -------------------------------------- | ------------------------- |
| Policy name                            | Corporate VPN Connections |
| Processing order                       | 1                         |
| Enabled                                | Yes                       |
| Access Type                            | Grant access              |
| Windows Groups                         | `CORP\GG_VPN_Users`       |
| NAS Port Type                          | Virtual (VPN)             |
| RADIUS client                          | VPN01-RRAS                |
| Authentication                         | EAP-TLS                   |
| NPS Certificate                        | `vpn01.corp.test`         |
| Ignore user account dial-in properties | Enabled                   |

### Verify NPS Auditing

```powershell
gpresult /scope computer /r
```

Verify that `NPS Auditing` appears under Applied Group Policy Objects.

Verify the effective audit policy:

```powershell
auditpol /get /subcategory:"Network Policy Server"
```

Expected result:

```text
System audit policy
Category/Subcategory                      Setting
Logon/Logoff
  Network Policy Server                   Success and Failure
```

### Verify the NPS Event Log Location

1. Open **Server Manager** → **Tools** → **Event Viewer**.
2. Navigate to **Windows Logs** → **Security**.
3. Click **Filter Current Log...**.
4. Under Event IDs, enter:

```text
6272,6273,6274
```

5. Click **OK**.

| Event ID | Description |
| --- | --- |
| 6272 | Network access granted |
| 6273 | Network access denied |
| 6274 | Network access request discarded |

> [!note]
> No VPN authentication events are expected at this stage because RRAS and the Always On VPN client profile have not yet been configured.
>


