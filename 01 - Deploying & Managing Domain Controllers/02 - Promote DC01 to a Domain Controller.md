### Objective

Install the *Active Directory Domain Services (AD DS)* and *DNS Server* roles to promote `DC01` to a Domain Controller.

---
## 1. Install Active Directory Domain Services (AD DS)

1. Open *Server Manager* → *Manage* → Add Roles and Features.
2. Installation Type: *Role-based or feature-based installation* → **Next**.
3. Server Selection: `DC01` → **Next**.
4. Server Roles: Select *Active Directory Domain Services* → *Add Features* → *DNS Server* → *Add Features* → **Next**.
5. Features: Leave the default selections → **Next**.
6. Active Directory Domain Services: Read the information → **Next**.
7. DNS Server: Read the information → **Next**.
8. Confirmation: Enable *Restart the destination server automatically if required* → **Yes** → **Install**.
9. Wait for the installation to finish → **Close**.

---
## 2. Open the Promotion Wizard

1. Open: *Server Manager* → Click the notification flag.
2. Select: **Promote this server to a domain controller**.

---
## 3. Deployment Configuration

1. Select: **Add a new forest**.
2. Root domain name: `corp.test`.
3. Click **Next**.

---
## 4. Domain Controller Options

1. Forest functional level: `Windows Server 2025`.
2. Domain functional level: `Windows Server 2025`.
3. Domain Name System (DNS): `Enabled`.
4. Global Catalog (GC): `Enabled`.
5. Read Only Domain Controller (RODC): `Disabled`.
6. Directory Services Restore Mode (DSRM): `<DSRM_PASSWORD>`.
7. Click **Next**.

> [!important]
> The Directory Services Restore Mode (DSRM) password is used to access the Domain Controller when Active Directory Domain Services is offline for maintenance or recovery.

---
## 5. DNS Options

1. A warning similar to the following is expected: *A delegation for this DNS server cannot be created...*
2. This warning is expected because `corp.test` is a new forest root domain without an existing parent DNS zone in which a delegation can be created. DNS delegation is not required for this standalone homelab environment.
3. Click **Next**.

---
## 6. Additional Options

1. The NetBIOS domain name: `CORP`
2. Click **Next**.

---
## 7. Paths

1. Database folder: `C:\Windows\NTDS`.
2. Log files folder: `C:\Windows\NTDS`.
3. SYSVOL folder: `C:\Windows\SYSVOL`.
4. Click **Next**.

---
## 8. Review Options

1. Review the configuration.
2. Click **Next**.

---
## 9. Prerequisites Check

1. Wait until validation completes.
2. Errors must be resolved before continuing.
3. Expected: *All prerequisite checks passed successfully*.
4. Click **Install**.

---
## 10. Automatic Restart

1. The server will restart automatically.
2. Do not interrupt the process.

---
## 11. Log On

1. After the restart, log in using: `CORP\Administrator`
2. Password: `<ADM_PASSWORD>`





