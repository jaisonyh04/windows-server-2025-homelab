### Purpose
Deploy Active Directory Certificate Services (AD CS).
Configure certificate templates and automatic certificate enrollment through Group Policy to support certificate-based authentication.

---
## 1. Install Active Directory Certificate Services

On `VPN01`:

1. Open **Server Manager** → **Manage** → **Add Roles and Features**.
2. Select **Role-based or feature-based installation**.
3. Select `VPN01`.
4. Under **Server Roles**, select **Active Directory Certificate Services**.
5. Click **Add Features**.
6. Continue to **Role Services**.
7. Select **Certification Authority**.
8. Click **Next** → **Install**.

---
## 2. Configure Active Directory Certificate Services

1. In **Server Manager**, click the notification flag.
2. Click **Configure Active Directory Certificate Services on the destination server**.
3. Credentials: `jaison-admin@corp.test` → **Next**.
4. Role Services: Select **Certification Authority** → **Next**.
5. Configure:

| Setting | Value |
| --- | --- |
| Setup Type | Enterprise CA |
| CA Type | Root CA |
| Private Key | Create a new private key |
| Cryptographic Provider | RSA#Microsoft Software Key Storage Provider |
| Key Length | 4096 |
| Hash Algorithm | SHA256 |
| Common Name | `CORP-Root-CA` |
| Validity Period | 5 years |
| Certificate Database | Default location |
| Certificate Database Log | Default location |

6. Review the configuration.
7. Click **Configure** → **Close**.

---
## 3. Create Active Directory Security Groups

On `DC01`:

1. Open **Active Directory Users and Computers**.
2. Navigate to **corp.test** → **Corp** → **Groups**.
3. Right-click `Groups` → **New** → **Group**.
4. Create the following groups:

| Group Name | Group Scope | Group Type |
| --- | --- | --- |
| `GG_VPN_Users` | Global | Security |
| `GG_VPN_Servers` | Global | Security |
| `GG_NPS_Servers` | Global | Security |

### Assign Group Membership

1. Double-click the corresponding security group.
2. Navigate to **Members** → **Add...**.
3. Add the following members:

| Group Name       | Members  |
| ---------------- | -------- |
| `GG_VPN_Users`   | `jsmith` |
| `GG_VPN_Servers` | `VPN01$` |
| `GG_NPS_Servers` | `VPN01$` |

4. When adding computer accounts, click **Object Types...** and enable **Computers**.
5. Click **Check Names** → **OK** → **Apply** → **OK**.
6. Restart `VPN01` to refresh its computer security group membership.

> [!note]
> `jsmith` represents an authorized corporate VPN user.
>
> `edavis` will be used to verify that unauthorized users do not receive VPN certificates.

---
## 4. Configure Certificate Revocation Publication

### Install IIS

1. On `VPN01`, open **Server Manager** → **Manage** → **Add Roles and Features**.
2. Select **Role-based or feature-based installation**.
3. Server Roles: Select **Web Server (IIS)** → Click **Add Features**.
4. Under **Role Services**, ensure the following are selected:

| Role Service               | Required |
| -------------------------- | -------- |
| Static Content Compression | Yes      |
| Request Filtering          | Yes      |
| IIS Management Console     | Yes      |

5. Click **Next** → **Install**.

### Configure the HTTP Publication Directory
1. Open **Server Manager** → **Tools** → **Internet Information Services (IIS) Manager**.
2. Expand `VPN01` → **Sites**.
3. Right-click **Default Web Site** → **Add Virtual Directory...**.
4. Configure:

| Setting | Value |
| --- | --- |
| Alias | `CertEnroll` |
| Physical path | `C:\Windows\System32\CertSrv\CertEnroll` |

5. Click **OK**.
6. Select `CertEnroll` → **Authentication**.
7. Verify that **Anonymous Authentication** is enabled.
8. Select **Anonymous Authentication** → **Edit...**.
9. Verify that **Specific user** is selected and the configured account is `IUSR`.
10. Click **OK**.

### Verify NTFS Permissions
1. Open **File Explorer**.
2. Navigate to `C:\Windows\System32\CertSrv`.
3. Right-click `CertEnroll` → **Properties** → **Security**.
4. Click **Advanced** → **Effective Access**.
5. Click **Select a user**.
6. Enter `IUSR` → **Check Names** → **OK**.

### Grant NTFS Permissions
1. Return to **Properties** → **Security**.
2. Click **Edit...** → **Add...**.
3. Enter `IUSR` → **Check Names** → **OK**.
4. Allow **Read & execute**, **List folder contents** and **Read**.
5. Click **Apply** → **OK**.

### Verify MIME Types

1. Return to **Internet Information Services (IIS) Manager**.
2. Navigate to **VPN01** → **Sites** → **Default Web Site** → **CertEnroll**.
3. Double-click **MIME Types**.
4. Verify that the following mappings exist:

| Extension | MIME Type |
| --- | --- |
| `.crl` | `application/pkix-crl` |
| `.crt` | `application/x-x509-ca-cert` |

5. If a mapping is missing, click **Add...**, enter the corresponding extension and MIME type, and click **OK**.
6. Return to `CertEnroll`.
7. Double-click **Directory Browsing**.
8. Verify that Directory Browsing is disabled.

### Configure the Certificate Revocation List
1. Open **Server Manager** → **Tools** → **Certification Authority**.
2. Expand `CORP-Root-CA`.
3. Right-click **Revoked Certificates** → **Properties**.
4. Configure:

| Setting | Value |
| --- | --- |
| CRL publication interval | 7 days |
| Publish Delta CRLs | Disabled |

5. Click **OK**.

> [!note]
> Delta CRLs are disabled to simplify certificate revocation management in this homelab.

### Configure the CRL Distribution Point (CDP)

1. Right-click `CORP-Root-CA` → **Properties**.
2. Navigate to **Extensions**.
3. Under **Select extension**, select **CRL Distribution Point (CDP)**.
4. Click **Add...**.
5. Enter:

```text
http://192.168.122.40/CertEnroll/<CaName><CRLNameSuffix><DeltaCRLAllowed>.crl
```

6. Click **OK**.
7. Select the newly created HTTP location.
8. Enable **Include in the CDP extension of issued certificates**.
9. Restart Active Directory Certificate Services.

> [!important]
> The HTTP location is used for certificate revocation retrieval. The CA publishes the actual CRL file to the local CertEnroll directory.

### Configure Authority Information Access (AIA)

1. Under **Select extension**, select **Authority Information Access (AIA)**.
2. Click **Add...**.
3. Enter:

```text
http://192.168.122.40/CertEnroll/<ServerDNSName>_<CaName><CertificateName>.crt
```

4. Click **OK**.
5. Select the newly created HTTP location.
6. Enable **Include in the AIA extension of issued certificates**.
7. Click **Apply** → **OK**.
8. Restart Active Directory Certificate Services.

### Publish the Certificate Revocation List

1. Expand `CORP-Root-CA`.
2. Right-click **Revoked Certificates** → **All Tasks** → **Publish**.
3. Select **New CRL**.
4. Click **OK**.

Open PowerShell and verify the published files:

```powershell
Get-ChildItem C:\Windows\System32\CertSrv\CertEnroll
```

Verify that the CA certificate and CRL files are present.

### Verify HTTP Publication

1. Open the following URL in a web browser:

```text
http://192.168.122.40/CertEnroll/CORP-Root-CA.crl
```

2. Verify that the CRL file can be downloaded.
3. Repeat the test using the actual `.crt` filename displayed in the CertEnroll directory.
4. Repeat the test with `10.10.10.40`.


> [!important]
> Verify HTTP publication from both virtual networks before remote VPN testing.
>


---
## 5. Create the VPN User Authentication Certificate Template

1. Open **Server Manager** → **Tools** → **Certification Authority**.
2. Expand `CORP-Root-CA`.
3. Right-click **Certificate Templates** → **Manage**.
4. Right-click **User** → **Duplicate Template**.

Configure the following tabs before saving the template.

### Compatibility

| Setting | Value |
| --- | --- |
| Certification Authority | Windows Server 2016 |
| Certificate Recipient | Windows 10 / Windows Server 2016 |

### General

| Setting | Value |
| --- | --- |
| Template display name | `VPN User Authentication` |
| Validity period | 1 year |
| Renewal period | 6 weeks |
| Publish certificate in Active Directory | Disabled |

### Request Handling

- Uncheck **Allow private key to be exported**.

### Cryptography

| Setting | Value |
| --- | --- |
| Provider Category | Key Storage Provider |
| Algorithm | RSA |
| Minimum key size | 2048 |

1. Select **Requests must use one of the following providers**.
2. Enable:

   - Microsoft Platform Crypto Provider.
   - Microsoft Software Key Storage Provider.

### Extensions

1. Select **Application Policies** → **Edit...**.
2. Retain only **Client Authentication**.
3. Click **OK**.

### Subject Name

1. Select **Build from this Active Directory information**.
2. Uncheck **Include e-mail name in subject name**.
3. Uncheck **E-mail name**.
4. Verify that **User principal name (UPN)** is enabled.

### Security

1. Click **Add...**.
2. Add `GG_VPN_Users`.
3. Configure:

| Permission | Allow |
| --- | --- |
| Read | Yes |
| Enroll | Yes |
| Autoenroll | Yes |

4. Remove `Domain Users`.
5. Retain the existing administrative permissions.
6. Click **OK**.

---
## 6. Create the VPN Server Authentication Certificate Template

1. In the Certificate Templates console, right-click **RAS and IAS Server** → **Duplicate Template**.

### General

| Setting | Value |
| --- | --- |
| Template display name | `VPN Server Authentication` |

### Request Handling

- Verify that *Allow private key to be exported* is disabled.

### Extensions

1. Select **Application Policies** → **Edit...**.
2. Select **Client Authentication** → **Remove**.
3. Click **Add...**.
4. Select **IP security IKE intermediate**.
5. Verify that only the following application policies remain:

| Application Policy | OID |
| --- | --- |
| Server Authentication | `1.3.6.1.5.5.7.3.1` |
| IP security IKE intermediate | `1.3.6.1.5.5.8.2.2` |

5. Click **OK**.

### Subject Name

1. Select **Supply in the request**.
2. Click **OK** when the warning appears.

### Security

1. Add `GG_VPN_Servers`.
2. Configure:

| Permission | Allow |
| --- | --- |
| Read | Yes |
| Enroll | Yes |

3. Remove `RAS and IAS Servers`.
4. Retain the existing administrative permissions.
5. Verify that general domain users and computers do not have enrollment permissions.
6. Click **OK**.

> [!important]
> Templates configured with *Supply in the request* allow the requester to specify certificate identities. Enrollment must be restricted to authorized principals.

---
## 7. Create the NPS Server Authentication Certificate Template

1. Right-click **RAS and IAS Server** → **Duplicate Template**.

### General

| Setting | Value |
| --- | --- |
| Template display name | `NPS Server Authentication` |

### Request Handling

- Verify that private key export is disabled.

### Extensions

Verify that **Server Authentication** is present under **Application Policies**.

### Subject Name

1. Retain **Build from this Active Directory information**.
2. Verify that **DNS name** is included in the subject alternative name.

### Security

1. Add `GG_NPS_Servers`.
2. Configure:

| Permission | Allow |
| --- | --- |
| Read | Yes |
| Enroll | Yes |

3. Remove `RAS and IAS Servers`.
4. Retain the existing administrative permissions.
5. Click **OK**.
6. Close the Certificate Templates console.

---
## 8. Publish the Certificate Templates

1. Open **Certification Authority**.
2. Expand `CORP-Root-CA`.
3. Right-click **Certificate Templates** → **New** → **Certificate Template to Issue**.
4. Select:

   - VPN User Authentication.
   - VPN Server Authentication.
   - NPS Server Authentication.

5. Click **OK**.

Verify that all three certificate templates appear under **Certificate Templates**.

---
## 9. Enroll the VPN Server Certificate

On `VPN01`:

1. Press `Win + R` → `certlm.msc`.
2. Right-click **Personal** → **All Tasks** → **Request New Certificate...**.
3. Click **Next**.
4. Select **Active Directory Enrollment Policy** → **Next**.
5. Select **VPN Server Authentication**.
6. Click **More information is required to enroll for this certificate**.

### Configure the Subject Name

| Setting | Value |
| --- | --- |
| Type | Common name |
| Value | `vpn.corp.test` |

Click **Add**.

### Configure the Alternative Name

| Setting | Value |
| --- | --- |
| Type | DNS |
| Value | `vpn.corp.test` |

Click **Add**.

7. Click **OK** → **Enroll** → **Finish**.

> [!important]
> The VPN endpoint configured in the client VPN profile must match the DNS identity in the VPN server certificate.
>
> `vpn.corp.test` will resolve to `192.168.122.40` from the simulated external network. External name resolution will be configured before VPN connectivity testing.

---
## 10. Enroll the NPS Server Certificate

On `VPN01`:

1. Press `Win + R` → `certlm.msc`.
2. Right-click **Personal** → **All Tasks** → **Request New Certificate...**.
3. Click **Next**.
4. Select **Active Directory Enrollment Policy** → **Next**.
5. Select **NPS Server Authentication**.
6. Click **Enroll** → **Finish**.

Expected DNS identity:

```text
vpn01.corp.test
```

---
## 11. Configure a GPO for Certificate Autoenrollment

On `DC01`:

1. Open **Group Policy Management**.
2. Navigate to **Forest: corp.test** → **Domains** → **corp.test** → **Corp** → **Users**.
3. Right-click `Users` → **Create a GPO in this domain, and Link it here...**.
4. Type:

```text
VPN Certificate Autoenrollment
```

5. Click **OK**.
6. Right-click `VPN Certificate Autoenrollment` → **Edit**.
7. Navigate to **User Configuration** → **Policies** → **Windows Settings** → **Security Settings** → **Public Key Policies**.
8. Open **Certificate Services Client - Auto-Enrollment**.
9. Configure:

| Setting | Value |
| --- | --- |
| Configuration Model | Enabled |
| Renew expired certificates, update pending certificates, and remove revoked certificates | Enabled |
| Update certificates that use certificate templates | Enabled |

10. Click **Apply** → **OK**.
11. Close the Group Policy Management Editor.

### Configure Security Filtering

1. Select `VPN Certificate Autoenrollment`.
2. Navigate to **Scope** → **Security Filtering**.
3. Remove `Authenticated Users`.
4. Click **Add...**.
5. Add `GG_VPN_Users`.
6. Navigate to **Delegation** → **Advanced**.
7. Click **Add...**.
8. Add `Domain Computers`.
9. Assign **Read** permission only.
10. Click **Apply** → **OK**.

Expected permissions:

| Security Principal | Read | Apply Group Policy |
| --- | --- | --- |
| `GG_VPN_Users` | Allow | Allow |
| `Domain Computers` | Allow | Not configured |

> [!note]
> Domain Computers requires Read permission because Windows retrieves user Group Policy using the computer security context.
>
> Certificate enrollment is restricted through both GPO security filtering and certificate template permissions.

---
## 12. Verification

### Verify the Certification Authority

On `VPN01`, run:

```powershell
Get-Service CertSvc
```

Expected result:

```text
Status   Name      DisplayName
------   ----      -----------
Running  CertSvc   Active Directory Certificate Services
```

Verify CA connectivity:

```powershell
certutil -ping
```

### Verify Published Certificate Templates

```powershell
certutil -CATemplates
```

Verify that all three custom certificate templates are listed.

### Verify the Server Certificates

1. Press `Win + R` → `certlm.msc`.
2. Navigate to **Personal** → **Certificates**.
3. Verify that both server certificates are present.

| Certificate Template | DNS Identity |
| --- | --- |
| VPN Server Authentication | `vpn.corp.test` |
| NPS Server Authentication | `vpn01.corp.test` |

4. Open each certificate.
5. Verify the issuing CA, validity period, private key, certificate template, Enhanced Key Usage and certification path.
6. Under **Details**, verify the HTTP CRL Distribution Point and Authority Information Access locations.

### Verify Certificate Revocation

1. Open the VPN Server Authentication certificate.
2. Navigate to **Details** → **Copy to File...**.
3. Export the certificate without its private key using DER encoded binary X.509 format.
4. Save it as `C:\Users\Public\vpn-server.cer`.

Run:

```powershell
certutil -verify -urlfetch C:\Users\Public\vpn-server.cer
```

Verify that certificate chain and revocation validation succeed.

### Verify the Trusted Root Certificate

On `WIN11-02`, while connected to `vnet-corp`:

1. Press `Win + R` → `certlm.msc`.
2. Navigate to **Trusted Root Certification Authorities** → **Certificates**.
3. Verify that `CORP-Root-CA` is present.

### Verify Certificate Autoenrollment

1. On `WIN11-02`, sign in as `CORP\mjohnson`.
2. Open PowerShell and run:

```powershell
gpupdate /force
```

3. Verify:

```powershell
gpresult /scope user /r
```

Expected output:

```text
Applied Group Policy Objects
-----------------------------
    VPN Certificate Autoenrollment
```

4. If necessary, trigger user certificate autoenrollment:

```powershell
certutil -user -pulse
```

5. Press `Win + R` → `certmgr.msc`.
6. Navigate to **Personal** → **Certificates**.
7. Open the issued user certificate.
8. Verify:

| Property | Expected Value |
| --- | --- |
| Issued to | `mjohnson` |
| Issued by | `CORP-Root-CA` |
| Certificate Template | VPN User Authentication |
| Enhanced Key Usage | Client Authentication |
| Subject Alternative Name | `mjohnson@corp.test` |
| Private Key | Present |
| Certificate Status | Valid |

### Verify Enrollment Restrictions

1. Sign out from `WIN11-02`.
2. Sign in as `CORP\edavis`.
3. Run:

```powershell
gpupdate /force
gpresult /scope user /r
```

4. Verify that `VPN Certificate Autoenrollment` is not applied.
5. Press `Win + R` → `certmgr.msc`.
6. Navigate to **Personal** → **Certificates**.
7. Verify that the user has not received a VPN User Authentication certificate.

> [!note]
> Corporate users receive their VPN certificates automatically through Group Policy without requiring administrative privileges or manual certificate enrollment.

---
## Key Concepts

### Active Directory Certificate Services (AD CS)
A Windows Server role used to issue, manage and revoke digital certificates for users, computers and services.

### Public Key Infrastructure (PKI)
A framework of certificates, cryptographic keys and trusted authorities used to establish digital identities and secure communications.

### Certification Authority (CA)
A trusted authority responsible for issuing, digitally signing and revoking certificates.

### Certificate Template
A predefined configuration that determines certificate properties, cryptographic requirements, intended purposes and enrollment permissions.

### Certificate Autoenrollment
A Windows mechanism that automatically requests, renews and manages certificates according to Group Policy and certificate template permissions.
