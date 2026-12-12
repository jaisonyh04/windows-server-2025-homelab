### Purpose

Promoting a server to a domain controller is only half the job, a good administrator confirms the promotion actually succeeded before building on top of it. 

---
## 1 - Check the Domain Controllers OU

1. Open *Server Manager* → *Tools* → *Active Directory Users and Computers*.
2. Expand `corp.test` → `Domain Controllers`.
3. Right-click `DC01` → **Properties**.
4. Review the settings and click **Cancel**.
5. Close the window.

> [!NOTE]
> **Domain Controllers OU**: 
> Active Directory automatically creates this built-in organizational unit when a domain is created. 
> It holds the computer accounts of the domain controllers in that domain.

---
## 2 - Check Active Directory Sites and Services

1. Open *Server Manager* → *Tools* → *Active Directory Sites and Services*.
2. Expand *Sites* → *Default-First-Site-Name* → *Servers*.
3. Right-click `DC01` → **Properties**.
4. Review the settings and click **Cancel**.
5. Close the window.

> [!NOTE]
> - **Active Directory Sites and Services**:
> Is the Windows management console used to configure AD sites, IP subnets, and replication between domain controllers. 
> - **Active Directory site**:
> A site represents one or more well-connected IP subnets. 
> Active Directory uses sites to help clients find a nearby domain controller and to manage replication between domain controllers.
> - **Default-First-Site-Name**:
> This is the initial site created when you set up a new Active Directory forest. 
> In this lab, the DC01 server object appears under Sites → Default-First-Site-Name → Servers. 
> This view shows which site DC01 belongs to.


---
## 3 - Check the DNS records

1. Open *Server Manager* → *Tools* → *DNS*.
2. Expand `DC01` → `Forward Lookup Zones` → `corp.test`.
3. Confirm that `DC01` Host (A) record points to `10.10.10.10`.
4. Under *Forward Lookup Zones* → `_msdcs.corp.test `→ `dc` → `_tcp`.
5. Verify that the `_ldap` SRV record points to `dc01.corp.test`.

> [!NOTE]
> - **Forward Lookup Zones**:
> These DNS zones answer queries that start with a name. In `corp.test`, the A record maps `dc01.corp.test` to `10.10.10.10`. 
> Active Directory also registers **SRV** records, which clients query to find domain controllers that provide services such as LDAP and Kerberos.
> 

### Create the Reverse Lookup Zone
1. Open *Server Manager* → *Tools* → *DNS*.
2. Expand `DC01`.
3. Right-click *Reverse Lookup Zones* → *New Zone...* → **Next**.
4. Configure the following settings.

| Setting                                 | Value                                                           |
| --------------------------------------- | --------------------------------------------------------------- |
| Zone type                               | Primary zone                                                    |
| Active Directory Zone Replication Scope | To all DNS servers running on domain controllers in this domain |
| Reverse lookup Zone Name                | IPv4 Reverse Lookup Zone                                        |
| Network ID                              | `10.10.10`                                                      |
| Dynamic update                          | Allow only secure dynamic updates                               |
5. Click **Finish**.

### Create the PTR record
1. Expand Reverse Lookup Zones.
2. Right-click `10.10.10.in-addr.arpa` → **New Pointer (PTR)...**.
3. Configure:

|Setting|Value|
|---|---|
|Host IP Address|`10.10.10.10`|
|Host name|`dc01.corp.test`|
4. Click **OK**.

> [!NOTE]
> Understanding Forward Lookup Zones with `nslookup`:
> 
> 1. `nslookup dc01.corp.test` — Start with a hostname. The configured DNS server returns `10.10.10.10` from the **Host (A) record** in the `corp.test` forward lookup zone.
> 2. `nslookup 10.10.10.10` — Start with an IP address. The DNS server returns `dc01.corp.test` if the **PTR record** exists in the reverse lookup zone.
> 3. `nslookup dc01.corp.test 10.10.10.10` — Repeat the forward lookup and explicitly ask `DC01`’s DNS service. The final `10.10.10.10` specifies which DNS server to query.
> 
> The first and third commands demonstrate **forward lookup** (`hostname → IP address`). The second demonstrates **reverse lookup** (`IP address → hostname`).

---
## 4 - Verify Domain Controller Health

On `DC01`, open PowerShell as Administrator.

1. Verify Active Directory health:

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
### **Command explanation**

|Parameter|Purpose|
|---|---|
|`/s:DC01`|Specifies the target Domain Controller.|
|`/test:DNS`|Executes the DNS diagnostic test.|
|`/DnsRecordRegistration`|Verifies required DNS record registration.|
|`/q`|Displays only errors (quiet mode).|

> [!NOTE]
> [DCDiag](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dcdiag): Microsoft provides `dcdiag` specifically for diagnosing Domain Controller functionality and DNS configuration.

