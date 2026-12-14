### Purpose

Join the client to the `corp.test` domain.

---
## 1 - Configure DNS Server

1. Open: *Settings* (**Win** `+` **I**) → *Network & internet* → *Advanced network settings*.
2. Click **Ethernet** → **More adapter options** → **Edit**.
3. Select **Internet Protocol Version 4 (TCP/IPv4)** → **Properties**.
4. Select **Use the following DNS server addresses** and enter:

```
Preferred DNS server: 10.10.10.10
```

5. Click **OK** → **Close**.

---
## 2 - Verify Network Configuration
 
 Run powershell as administrator:

```powershell
Get-NetIPConfiguration
```

Example output:

```powershell
InterfaceAlias       : Ethernet
InterfaceIndex       : 5
InterfaceDescription : Intel(R) 82574L Gigabit Network Connection
NetProfile.Name      : Network
IPv4Address          : 10.10.10.185
IPv6DefaultGateway   :
IPv4DefaultGateway   : 10.10.10.1
DNSServer            : 10.10.10.10
```

---
## 3 - Verify Connectivity with the Domain

1. Open PowerShell and run: 

```powershell
ping DC01
```

Example Output:

```powershell
PS C:\WINDOWS\system32> ping DC01

Pinging dc01.corp.test [10.10.10.10] with 32 bytes of data:
Reply from 10.10.10.10: bytes=32 time<1ms TTL=128
Reply from 10.10.10.10: bytes=32 time=1ms TTL=128
Reply from 10.10.10.10: bytes=32 time<1ms TTL=128
Reply from 10.10.10.10: bytes=32 time<1ms TTL=128

Ping statistics for 10.10.10.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 1ms, Average = 0ms
```


---
## 4 - Verify DNS Resolution

Run powershell as administrador:

```powershell
Resolve-DnsName corp.test
```

Example output:

```powershell
Name                                           Type   TTL   Section    IPAddress
----                                           ----   ---   -------    ---------
corp.test                                      A      600   Answer     10.10.10.10
```

---
## 5 - Validate DC discovery

```powershell
nltest /dsgetdc:corp.test
```

Example output:

```powershell
PS C:\Windows\system32> nltest /dsgetdc:corp.test
           DC: \\DC01.corp.test
      Address: \\10.10.10.10
     Dom Guid: 961c26de-08c2-49b6-9309-9fcc274d979e
     Dom Name: corp.test
  Forest Name: corp.test
 Dc Site Name: Default-First-Site-Name
Our Site Name: Default-First-Site-Name
        Flags: PDC GC DS LDAP KDC TIMESERV GTIMESERV WRITABLE DNS_DC DNS_DOMAIN DNS_FOREST CLOSE_SITE FULL_SECRET WS DS_8 DS_9 DS_10 KEYLIST 0x40000
The command completed successfully
```

---
## 6 - Join the Domain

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


---
## 7 - Log On with a Domain Account

1. Select: `Other User`
2. Sign in using: Username: `jaison-admin@corp.test`, Password: `<ADM_PASSWORD>`.

---
## 8 - Verify Domain Membership

1. Open PowerShell as administrator and run:

```powershell
systeminfo
```

Expected output:

```powershell
Domain: corp.test
```

---
## 9 - Verify the computer's trust relationship with Active Directory

Open PowerShell as administrator and run: 

```powershell
Test-ComputerSecureChannel -Verbose
```

Expected result:

```powershell
VERBOSE: Performing the operation "Test-ComputerSecureChannel" on target "WIN11-01".
True
VERBOSE: The secure channel between the local computer and the domain corp.test is in good condition.
```

---
## 10 - Move WIN11-01 to the correct OU [IMPORTANT]

1. On `DC01`, open *Server Manager* → *Tools* → *Active Directory Users and Computers*.
2. Navigate to: `corp.test` → `Computers` (This is the default container).
3. Right-click `WIN11-01` → **Move...**.
4. Select: `corp.test` → `Corp` → `Computers` → `Desktops`
5. Double-click `WIN11-01` and enter a description.

