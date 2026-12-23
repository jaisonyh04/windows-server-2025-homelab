### Purpose

Deploy `WIN11-02` as a corporate laptop, join it to the `corp.test` domain and provision the certificates required for Microsoft Always On VPN through Group Policy.

---
## 1. Configure and Deploy the Virtual Machine

| Hardware     | Configuration                           |
| ------------ | --------------------------------------- |
| **Name**     | `WIN11-02`                              |
| **Chipset**  | Q35                                     |
| **Firmware** | UEFI / OVMF_CODE.secboot                |
| **CPU**      | 4 vCPU / host-passthrough               |
| **RAM**      | 4096 MB                                 |
| **Disk**     | VirtIO Block, 68 GB                     |
| **Storage**  | CD-ROM device / SATA / `virtio-win.iso` |
| **Network**  | VirtIO / Virtual network `vnet-corp`    |
| **Video**    | QXL                                     |
| **Display**  | SPICE                                   |
| **TPM**      | Emulated / CRB / 2.0                    |
| **OS**       | Windows 11 Pro                          |

> [!important]
> During Windows installation, if the disk or network adapter is not detected, select **Load driver** and browse the VirtIO driver ISO.
>
> - **VirtIO Block:** `viostor\w11\amd64`
> - **VirtIO Network:** `NetKVM\w11\amd64`

---
## 2. Install VirtIO Guest Tools

1. Open **File Explorer** → **This PC**.
2. Open the `virtio-win` CD drive.
3. Run `virtio-win-guest-tools.exe`.
4. Complete the installation.
5. Restart the computer.

---
## 3. Rename the Computer

1. Press `Win + I` → **Home** → **Rename**.
2. Type: `WIN11-02`.
3. Restart the computer.

---
## 4. Verify Time Zone

1. Press **Win** `+` **I** → Time & language → Date & time.
2. Check and set the time zone correctly.

---
## 5. Verify Internet Connectivity

- Open powershell an run:

```powershell
Test-NetConnection www.microsoft.com -Port 443
```

---
## 6. Update Windows

1. Press `Win + I` → **Windows Update**.
2. Click **Check for updates**.
3. Install all applicable updates and restart the computer if required.
4. Check for updates again to verify that no applicable updates remain pending.

---
## 7. Verify Device Manager

1. Right-click **Start** → **Device Manager**.
2. Verify that there are no important devices marked with a warning icon or listed as `Unknown device`.

---
## 8. Configure DNS Server

1. Open: *Settings* (**Win** `+` **I**) → *Network & internet* → *Advanced network settings*.
2. Click **Ethernet** → **More adapter options** → **Edit**.
3. Select **Internet Protocol Version 4 (TCP/IPv4)** → **Properties**.
4. Select **Use the following DNS server addresses** and enter:

```
Preferred DNS server: 10.10.10.10
```

5. Click **OK** → **Close**.

---
## 9. Verify Network Configuration

Run powershell as administrator:

```powershell
Get-NetIPConfiguration
```

---
## 10. Verify Connectivity with the Domain

### DNS resolution
```powershell
Resolve-DnsName corp.test
```

### Validate DC discovery
```powershell
nltest /dsgetdc:corp.test
```

---
## 11. Verify Certification Authority Connectivity

```powershell
certutil -config "VPN01.corp.test\CORP-Root-CA" -ping
```

Expected result:

```text
Server "CORP-Root-CA" ICertRequest2 interface is alive
CertUtil: -ping command completed successfully.
```

---
## 12. Join WIN11-02 to the Active Directory Domain

1. Open: *Settings* → *System* → *About* → **Domain or workgroup**.
2. Click **Change...**.
3. Under *Member of*, Select *Domain*.
4. Enter: `corp.test`.
5. Click **OK**.
6. Provide administrative credentials: 

```
Username: jaison-admin@corp.test
Password: <ADM_PASSWORD>
```

8. Expected: `Welcome to the corp.test domain`.
9. Restart.
10. Sign in using `jaison-admin@corp.test`.

---
## 13. Move WIN11-02 to the Laptops OU

1. On `DC01`, open **Active Directory Users and Computers**.
2. Locate the `WIN11-02` computer object.
3. Right-click `WIN11-02` → **Move...**.
4. Navigate to **corp.test** → **Corp** → **Computers** → **Laptops**.
5. Click **OK**.

---
## 14. Verification

### Verify the secure channel with the domain

```powershell
Test-ComputerSecureChannel -Verbose
```

Expected result:

```text
True
```

### Verify Applied Computer Group Policies

```powershell
gpresult /scope computer /r
```

### Verify the Trusted Root Certificate

1. Press `Win + R` → `certlm.msc`.
2. Navigate to **Trusted Root Certification Authorities** → **Certificates**.
3. Verify that `CORP-Root-CA` is present.

> [!note]
> The Enterprise Root CA certificate is distributed to domain-joined computers through Active Directory.
>

### Verify Certificate Autoenrollment

1. On `WIN11-02`, sign in as `CORP\jsmith`.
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




