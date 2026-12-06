### Purpose
Configure Zabbix to monitor critical Active Directory Domain Services and DNS services on `DC01`, detect service failures, and verify DNS functionality.

---
## 1 - Identify Critical Windows Services

On `DC01`, open PowerShell and run:

```
Get-Service NTDS,DNS,Netlogon,KDC,DFSR,ADWS
```

Expected output:

```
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
## 2 - Verify Existing Windows Service Monitoring

1. Navigate to **Data collection** → **Hosts**.
2. Click the ellipsis (**...**) next to `DC01` → **Discovery**.
3. Locate **Windows services discovery**.
4. Verify that the discovery rule is enabled.
5. Select the discovery rule and click **Execute now**.
6. Allow a few minutes for discovery to complete.

---
## 3 - Verify Active Directory Service Monitoring

1. Navigate to **Monitoring** → **Latest data**.
2. Click **Reset** to reset previous filters.
3. Under **Hosts**, select `DC01`.
4. Under **Name**, enter `State of service`.
5. Click **Apply**.
6. Locate the following monitoring items:

|Monitoring item|Expected state|
|---|---|
|State of service "NTDS"|Running (0)|
|State of service "DNS"|Running (0)|
|State of service "Netlogon"|Running (0)|
|State of service "KDC"|Running (0)|
|State of service "DFSR"|Running (0)|
|State of service "ADWS"|Running (0)|

---
## 4 - Verify Service Failure Triggers

1. Navigate to Data collection → Hosts.
2. Click the ellipsis (**...**) next to `DC01` → Click **Triggers**.
3. Search for **NTDS**.
4. Verify that the corresponding service failure trigger exists and is enabled.
5. Repeat for **DNS**, **Netlogon**, **KDC**, **DFSR**, and **ADWS**.

---
## 5 - Configure DNS Resolution Monitoring

> [!NOTE]
> A running DNS service does not necessarily mean that DNS queries are being resolved successfully. 
> Configure additional items to verify actual DNS functionality.

### 5.1 - Create the DNS A Record Item

1. Navigate to **Data collection** → **Hosts**.
2. Click the ellipsis (**...**) next to `Zabbix server` → **Items** → **Create item**.
3. Configure the following parameters:

| Setting                 | Value                                   |
| ----------------------- | --------------------------------------- |
| **Name**                | DC01 - DNS A record resolution          |
| **Type**                | Zabbix agent                            |
| **Key**                 | `net.dns[10.10.10.10,dc01.corp.test,A]` |
| **Type of information** | Numeric (unsigned)                      |
| **Update interval**     | `1m`                                    |
| **Enabled**             | Checked                                 |

5. Click **Test** → **Get value and test**.
6. Expected result: `1`.
7. Click **Close (X)** → **Add**.

### 5.2 - Create the Active Directory SRV Record Item

Repeat the previous procedure with the following parameters:

| Setting                 | Value                                                     |
| ----------------------- | --------------------------------------------------------- |
| **Name**                | DC01 - AD LDAP SRV record resolution                      |
| **Type**                | Zabbix agent                                              |
| **Key**                 | `net.dns[10.10.10.10,_ldap._tcp.dc._msdcs.corp.test,SRV]` |
| **Type of information** | Numeric (unsigned)                                        |
| **Update interval**     | `1m`                                                      |
| **Enabled**             | Checked                                                   |

> [!important]
> The `net.dns` key returns `1` when DNS resolution succeeds and `0` when it fails.
> These items are configured on the `Zabbix server` host rather than `DC01` so that DNS queries originate from Ubuntu, independently verifying DNS functionality over the network.

---
## 6 - Configure DNS Failure Triggers

1. Navigate to **Data collection** → **Hosts**.
2. Click the ellipsis (**...**) next to `Zabbix server` → **Triggers** → **Create trigger**.

### 6.1 - DNS A Record Failure

| Setting    | Value                                                            |
| ---------- | ---------------------------------------------------------------- |
| Name       | DC01: DNS A record resolution failed                             |
| Severity   | High                                                             |
| Expression | `max(/Zabbix server/net.dns[10.10.10.10,dc01.corp.test,A],#3)=0` |
| Enabled    | Checked                                                          |
- Click **Add**.

### 6.2 - Active Directory SRV Record Failure

Create another trigger:

| Setting    | Value                                                                              |
| ---------- | ---------------------------------------------------------------------------------- |
| Name       | DC01: AD LDAP SRV record resolution failed                                         |
| Severity   | High                                                                               |
| Expression | `max(/Zabbix server/net.dns[10.10.10.10,_ldap._tcp.dc._msdcs.corp.test,SRV],#3)=0` |
| Enabled    | Checked                                                                            |
- Click **Add**.

> [!NOTE]
> These expressions generate a problem when three consecutive DNS checks return `0`, reducing alerts caused by temporary connectivity failures.
<img width="1461" height="114" alt="Screenshot_20261205_195643" src="https://github.com/user-attachments/assets/26261009-b793-4d87-88a4-a9bdb3eececa" />

---
## 7 - Verify DNS Monitoring

1. Navigate to **Monitoring** → **Latest data**.
2. Click **Reset** to reset the filters.
3. Under **Hosts** select `Zabbix server` → **Apply**.
4. You should see the following items:

|Host|Name|Last value|
|---|---|---|
|Zabbix server|DC01 - DNS A record resolution|1|
|Zabbix server|DC01 - AD LDAP SRV record resolution|1|

> [!NOTE]
> The A record should resolve to `10.10.10.10`, and the SRV record should identify `dc01.corp.test` as an LDAP server.

<img width="1736" height="564" alt="image" src="https://github.com/user-attachments/assets/09425326-5084-4fa6-89f5-3da8b18cf025" />
