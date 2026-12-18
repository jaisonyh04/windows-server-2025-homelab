### Purpose
Configure SSTP server authentication and authorize Active Directory users to establish VPN connections to `DC01` using their domain credentials.

---
## 1. Create a Self-Signed Certificate

On `DC01`, open PowerShell as Administrator:

```powershell
$cert = New-SelfSignedCertificate `
    -DnsName "vpn.corp.test" `
    -CertStoreLocation "Cert:\LocalMachine\My" `
    -FriendlyName "SSTP VPN Certificate" `
    -Type SSLServerAuthentication `
    -KeyAlgorithm RSA `
    -KeyLength 2048 `
    -HashAlgorithm SHA256 `
    -NotAfter (Get-Date).AddYears(2)
```

> [!NOTE]
> This creates a server authentication certificate valid for two years and stores it in the Local Computer certificate store.

### Verify the certificate:
1. Press **Win** `+` **R** → `certlm.msc`.
2. Navigate to Personal → Certificates.
3. Verify that the certificate for `vpn.corp.test` exists.
<img width="1277" height="765" alt="Screenshot_20261217_160517" src="https://github.com/user-attachments/assets/b6430126-9ca5-44ad-a1cb-c10b2ecb8f4c" />

---
## 2. Assign the Certificate to RRAS

1. Open *Server Manager* → *Tools* → *Routing and Remote Access*.
2. Right-click `DC01` → **Properties** → **Security**.
3. Under *SSL Certificate Binding*, select  `vpn.corp.test`.
4. Click **Apply** → **Yes** → **OK**.

> [!NOTE]
> The certificate allows VPN clients to authenticate the server and establish an encrypted SSTP tunnel.

---
## 3. Configure Windows Authentication

1. In _Routing and Remote Access_, right-click `DC01` → **Properties** → **Security**.
2. Configure the following settings:

|Setting|Value|
|---|---|
|Authentication provider|Windows Authentication|
|Accounting provider|Windows Accounting|
3. Click **Authentication Methods...**.
4. Enable *Microsoft encrypted authentication version 2 (MS-CHAP v2)*.
5. Disable the remaining authentication methods.
6. Click **OK** → **Apply** → **OK**.

> [!NOTE]
> - Windows Authentication allows RRAS to validate VPN credentials against Active Directory without deploying an additional RADIUS server.
> - MS-CHAP v2 is a legacy password-based authentication method. It is used here for learning purposes within an isolated, certificate-validated SSTP tunnel.

---
## 4. Authorize a Domain User

1. Open *Server Manager* → *Tools* → Active Directory Users and Computers.
2. Navigate to `Corp` → `Users`.
3. Select `jsmith` as the standard domain user for VPN testing.
4. Right-click the user → **Properties** → **Dial-in**.
5. Under *Network Access Permission*, select **Allow access**.
6. Click **Apply** → **OK**.

> [!NOTE]
> This explicitly authorizes the selected domain user to establish remote access connections.

---
## 5. Export the VPN Certificate

1. On `DC01`, create the following folder:

```plain text
C:\Certificates
```

2. Open PowerShell as Administrator and export the VPN certificate:

```powershell
Get-ChildItem Cert:\LocalMachine\My |
    Where-Object { $_.Subject -eq "CN=vpn.corp.test" } |
    Export-Certificate -FilePath "C:\Certificates\vpn.corp.test.cer"
```

3. Verify that `vpn.corp.test.cer` exists in `C:\Certificates`.

> [!NOTE]
> The exported certificate will be imported into the Trusted Root Certification Authorities store on `WIN11-02`.

---
## 6. Verify Windows Firewall Configuration

1. Press **Win + R** → `wf.msc`.
2. Select **Inbound Rules**.
3. Locate **Secure Socket Tunneling Protocol (SSTP-In)**.
4. Verify that the rule is enabled.
5. Right-click the rule → **Properties**.
6. Verify the following settings:

|Setting|Value|
|---|---|
|Direction|Inbound|
|Protocol|TCP|
|Local port|443|
|Action|Allow|
|Status|Enabled|

> [!NOTE]
> If the rule is disabled, enable it. 
> Do not disable Windows Firewall.

---
## 7. Restart Routing and Remote Access

1. Open *Server Manager* → *Tools* → *Routing and Remote Access*.
2. Right-click `DC01` → **All Tasks** → **Restart**.
3. Wait for the service to restart.

---
### Key Concepts
#### SSTP (Secure Socket Tunneling Protocol)
A VPN protocol that encapsulates PPP traffic within a TLS-protected HTTPS connection using TCP port 443.
#### Server Authentication
The VPN client validates the server's certificate to verify its identity before establishing the encrypted connection.
#### Self-Signed Certificate
A certificate signed using its own private key rather than by a trusted Certificate Authority (CA). Clients must explicitly trust it.
#### MS-CHAP v2
A challenge-response authentication protocol used to validate username and password credentials without directly transmitting the plaintext password.
#### Authentication and Authorization
- Authentication: Verifies the user's identity.
- Authorization: Determines whether the authenticated user is permitted to establish a VPN connection.
#### Windows Authentication
Allows RRAS to authenticate users through Windows security mechanisms and Active Directory domain accounts.
