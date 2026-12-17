### Purpose

Configure Windows LAPS for computers in the `Computers` OU and its child OUs, including `Desktops` and `Laptops`, where Group Policy inheritance applies.
Each computer backs up the encrypted password of its **built-in local Administrator account** to Active Directory. 
A Domain Admin can retrieve it when needed. 
Windows LAPS manages one local account per computer in this setup. 
Other members of the local **Administrators** group keep their own passwords.

### Lab Environment

| Component                   | Configuration                                  |
| --------------------------- | ---------------------------------------------- |
| Active Directory domain     | `corp.test`                                    |
| Domain controller           | `DC01` · `Windows Server 2025` · `10.10.10.10` |
| Verification workstation    | `WIN11-01` · `Windows 11 Pro`                  |
| Target OU                   | `OU=Computers,OU=Corp,DC=corp,DC=test`         |
| Local administrator account | `Built-in local Administrator`                 |
| Group Policy Object         | `Windows LAPS`                                 |
| Password backup destination | `Windows Server Active Directory`              |
### Prerequisites

- `WIN11-01` is joined to `corp.test` and can reach `DC01`.
- The account used for the schema update is a member of **Schema Admins**. By default, the forest-root `CORP\Administrator` account is a member.
- The domain functional level is **Windows Server 2016 or higher** to support encrypted password backup.

### Information source

- [Get started with Windows LAPS and Windows Server Active Directory](https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-scenarios-windows-server-active-directory)

---
## 1 - Verify the workstation OU and Domain Functional Level

On `DC01`, open Windows PowerShell as administrator and run:

Verify the workstation OU:

```
Get-ADComputer -Identity WIN11-01 | Select-Object DistinguishedName
```

Expected output:

```powershell
DistinguishedName
-----------------
CN=WIN11-01,OU=Desktops,OU=Computers,OU=Corp,DC=corp,DC=test
```


Verify Domain Functional level:

```
Get-ADDomain | Select-Object DNSRoot, DomainMode
```

Expected output:

```powershell
DNSRoot          DomainMode
-------          ----------
corp.test Windows2025Domain
```

---
## 2 - Update the Windows Server Active Directory Schema

Before you can use Windows LAPS, you must update the Windows Server Active Directory schema.

1. On `DC01`, sign in as `CORP\Administrator`.
2. Open Windows PowerShell as administrator and run:

```powershell
Update-LapsADSchema -Verbose
```

> [!important]
> The schema extension is performed once per forest. 
> Continue only after `Update-LapsADSchema` completes successfully.

---
## 3 - Grant the managed device permission to update its password

When you use Windows LAPS to manage a password on a device, that managed device needs to be granted permission to update its password. You can perform this action by setting inheritable permissions on the organizational unit (OU) that contains the device.

Open Windows PowerShell as administrator and run:

```powershell
Set-LapsADComputerSelfPermission -Identity 'OU=Computers,OU=Corp,DC=corp,DC=test'
```

> [!important]
> This grants computers in that OU permission to back up their **own** LAPS passwords to Active Directory.

---
## 4 - Configure the Windows LAPS GPO

1. On `DC01`, open *Server Manager* → *Tools* → *Group Policy Management*.
2. Navigate to: `Forest: corp.test` → `Domains` → `corp.test` → `Corp` → `Computers`.
3. Right-click `Computers` OU → **Create a GPO in this domain, and Link it here**. 
4. Name it `Windows LAPS`. 
5. Under **Scope** → **Security Filtering**, confirm that **Authenticated Users** is listed.
6. Right-click the GPO and select **Edit**. 
7. Navigate to: *Computer Configuration* → *Policies* → *Administrative Templates* → *System* → *LAPS*. 
8. Apply these settings:

| Policy                                       | Setting                        |
| -------------------------------------------- | ------------------------------ |
| **Configure password backup directory**      | `Enabled` → `Active Directory` |
| **Enable password encryption**               | `Enabled`                      |
| **Name of administrator account to manage**  | `Not Configured`               |
| **Configure authorized password decryptors** | `Not Configured`               |

> [!important]
> When you don't configure a given setting, the default value is applied. Make sure you understand the default values of settings. 
> For example, if you enable password encryption but don't configure the `ADPasswordEncryptionPrincipal` setting, the password is encrypted so that only `Domain Admins` can decrypt it. You can configure `ADPasswordEncryptionPrincipal` with a different setting if you want users besides Domain Admins to be able to decrypt it.

<img width="1277" height="766" alt="Screenshot_20261206_191819" src="https://github.com/user-attachments/assets/f0dc5fb5-92fe-453f-afbe-7037a525b542" />

---
## 5 - Apply the Policy and Verify Backup

1. On `WIN11-01`, open Windows PowerShell as administrator and run:

```powershell
gpupdate /force
```

```powershell
gpresult /scope computer /r
```

```powershell
Invoke-LapsPolicyProcessing
```

2. Confirm the `Windows LAPS` GPO appears under **Applied Group Policy Objects**.
3. Open *Event Viewer* (`Win` **+** `R` → `eventvwr.msc`).
4. Navigate to: *Applications and Services Logs* → *Microsoft* → *Windows* → *LAPS* → *Operational*.
5. A recent event `10018` confirms that Windows LAPS backed up the password to AD.
<img width="1277" height="765" alt="Screenshot_20261206_192208" src="https://github.com/user-attachments/assets/3de9fd4d-0d11-4a5b-b867-b14654cadb10" />

---
## 6 - Retrieve the Password

On `DC01`, run the following as a Domain Admin:

```
Get-LapsADPassword -Identity WIN11-01 -AsPlainText
```

Example output:

```powershell
ComputerName        : WIN11-01
DistinguishedName   : CN=WIN11-01,OU=Desktops,OU=Computers,OU=Corp,DC=corp,DC=test
Account             : Administrator
Password            : <LAPS_PASSWORD>
PasswordUpdateTime  : 2026-12-06 19:19:31
ExpirationTimestamp : 2027-01-05 19:19:31
Source              : EncryptedPassword
DecryptionStatus    : Success
AuthorizedDecryptor : CORP\Domain Admins
```


> [!important]
> Verify that: 
>-  `Account` shows the workstation’s built-in local Administrator account name, 
> - `Source` is `EncryptedPassword`, and 
> - `DecryptionStatus` is `Success`.

