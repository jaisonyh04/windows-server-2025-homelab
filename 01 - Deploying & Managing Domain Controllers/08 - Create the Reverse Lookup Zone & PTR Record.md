### Objective
Configure a DNS reverse lookup zone on `DC01` and create a Pointer (PTR) record to enable reverse DNS resolution within the `corp.test` domain.

---
## 1. Create the Reverse Lookup Zone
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

## 2. Create the PTR record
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
