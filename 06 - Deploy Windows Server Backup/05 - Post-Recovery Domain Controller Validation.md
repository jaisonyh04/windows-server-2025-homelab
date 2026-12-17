### Purpose
Validate the functionality and integrity of the Domain Controller following a Bare Metal Recovery (BMR).

---
## 1. Perform an authoritative synchronization of SYSVOL

1. Sign in to `DC01` using a Domain Admin account with credentials valid at the time of the backup.
2. Open **Server Manager** → **Tools** → **Active Directory Users and Computers**.
3. Under **View**, enable **Advanced Features** and **Users, Contacts, Groups, and Computers as containers**.
4. Navigate to:

```
corp.test
└── Domain Controllers
    └── DC01
        └── DFSR-LocalSettings
            └── Domain System Volume
                └── SYSVOL Subscription
```

5. Right-click `SYSVOL Subscription` → **Properties**.
6. Select **Attribute Editor**.
7. Locate `msDFSR-Options` and click **Edit**.
8. Set the value to `1`.
9. Click **OK**.
10. Open PowerShell as Administrator:

```
Restart-Service DFSR -PassThru
```

11. Open **Server Manager** → **Tools** → **Event Viewer**.
12. Navigate to **Applications and Services Logs** → **DFS Replication**.
13. In the **Actions** panel, click **Filter Current Log...**.
14. In the **Event IDs** field, enter `4602`.
15. Click **OK**.
16. Select the most recent event and click the **General** tab.
17. Expected result:

```
The DFS Replication service successfully initialized the SYSVOL replicated folder at local path C:\WINDOWS\SYSVOL\domain. This member is the designated primary member for this replicated folder. No user action is required. To check for the presence of the SYSVOL share, open a command prompt window and then type "net share". 
```

---
## 2. Verify network configuration

1. Open PowerShell as Administrator and run:

```powershell
Get-NetIPConfiguration
```

Example output:

```powershell
InterfaceAlias       : Ethernet
InterfaceIndex       : 7
InterfaceDescription : Red Hat VirtIO Ethernet Adapter
NetProfile.Name      : corp.test
IPv4Address          : 10.10.10.10
IPv6DefaultGateway   :
IPv4DefaultGateway   : 10.10.10.1
DNSServer            : ::1
                       10.10.10.10
```

> [!important]
> Confirm that `DC01` retains its original network configuration.

---
## 3. Critical Windows Services

On `DC01`, open PowerShell and run:

```powershell
Get-Service NTDS,DNS,Netlogon,KDC,DFSR,ADWS
```

Expected output:

```powershell
Status   Name               DisplayName
------   ----               -----------
Running  ADWS               Active Directory Web Services
Running  DFSR               DFS Replication
Running  DNS                DNS Server
Running  KDC                Kerberos Key Distribution Center
Running  Netlogon           Netlogon
Running  NTDS               Active Directory Domain Services
```

---
## 4. Verify DNS

Open PowerShell as Administrator and run:

```powershell
Resolve-DnsName dc01.corp.test
Resolve-DnsName 10.10.10.10
```

---
## 5. Verify Domain Controller Health

1. Open PowerShell as Administrator and run:

```powershell
dcdiag /s:DC01
```

2. Verify DNS functionality and record registration:

```powershell
dcdiag /s:DC01 /test:DNS /DnsRecordRegistration
```

3. Review the diagnostic results.
4. Verify that all executed tests pass successfully.
5. Investigate any failed tests before continuing.

---
## 6. Verify domain functionality from WIN11-01

1. Start `WIN11-01` after confirming that `DC01` is operational.
2. Sign in using an existing domain user account.
3. Open PowerShell as Administrator:

```powershell
Test-ComputerSecureChannel -Verbose
```

Expected output:

```powershell
VERBOSE: Performing the operation "Test-ComputerSecureChannel" on target "WIN11-01".
True
VERBOSE: The secure channel between the local computer and the domain corp.test is in good condition.
```

4. Verify DNS resolution

```powershell
Resolve-DnsName DC01.corp.test
```

Expected output:

```powershell
Name                                           Type   TTL   Section    IPAddress
----                                           ----   ---   -------    ---------
DC01.corp.test                                 A      3600  Answer     10.10.10.10
```

5. Verify SMB connectivity

```powershell
Test-NetConnection DC01.corp.test -Port 445
```

Example output:

```powershell
ComputerName     : DC01.corp.test
RemoteAddress    : 10.10.10.10
RemotePort       : 445
InterfaceAlias   : Ethernet
SourceAddress    : 10.10.10.148
TcpTestSucceeded : True
```

6. Verify Group Policy processing:

```powershell
gpupdate /force
gpresult /r
```

---
## Official documentation

- [Microsoft Performing a full server recovery](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-perform-full-server-recovery)
- [Microsoft Performing an authoritative synchronization of DFSR-replicated SYSVOL](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-authoritative-recovery-sysvol)
- [Microsoft Perform initial Active Directory recovery](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/ad-forest-recovery-perform-initial-recovery)