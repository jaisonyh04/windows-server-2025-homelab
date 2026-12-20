### Objective
Configure a GPO to allow authorized IT administrators to remotely manage desktop workstations using Computer Management, MMC, and RSAT.
Restrict remote management firewall exceptions to `DC01` and `WIN11-01`.

### Prerequisites

- Desktop workstations are joined to `corp.test`.
- Desktop computer objects are located in the `Desktops` OU.
- RSAT is installed on `WIN11-01`.
- `DC01` and `WIN11-01` use static or reserved IPv4 addresses.
- An administrative account with appropriate permissions.

---
## 1 - Verify the Administration Computers' IP Addresses

1. On `DC01` and `WIN11-01`, open PowerShell and run:

```powershell
ipconfig
```

2. Identify the IPv4 addresses associated with `vnet-corp`.

| Computer | Role | IPv4 Address |
| --- | --- | --- |
| DC01 | Domain Controller | 10.10.10.10 |
| WIN11-01 | IT Administration Workstation | Verified IPv4 address |

> [!IMPORTANT]
> Both administration computers must use static or reserved IPv4 addresses to prevent remote management connectivity issues caused by IP address changes.

---
## 2 - Configure the GPO

1. Open *Server Manager* → *Tools* → *Group Policy Management*.
2. Navigate to: `Forest: corp.test` → `Domains` → `corp.test`.
3. Right-click `Group Policy Objects` → **New**.
4. Type `Remote Computer Management` and click **OK**.
5. Right-click `Remote Computer Management` → **Edit**.
6. Navigate to: *Computer Configuration* → *Policies* → *Windows Settings* → *Security Settings* → *Windows Defender Firewall with Advanced Security* → *Windows Defender Firewall with Advanced Security* → *Inbound Rules*.
7. Right-click **Inbound Rules** → **New Rule...**.
8. Select **Predefined**.
9. Select **Core Networking Diagnostics** from the drop-down list → Click **Next**.
10. Select *Core Network Diagnostics – ICMP Echo Request (ICMPv4-In)*, *Domain Profile* → Click **Next**.
11. Select **Allow the connection** → Click **Finish**.
12. Repeat the procedure for the remaining predefined firewall rule groups.

| Predefined Firewall Rule Group           | Purpose                              | Firewall Rule Scope |
| ---------------------------------------- | ------------------------------------ | ------------------- |
| Remote Event Log Management              | Event Viewer                         | Domain              |
| Remote Service Management                | Services                             | Domain              |
| Remote Scheduled Tasks Management        | Task Scheduler                       | Domain              |
| Remote Volume Management                 | Disk Management                      | Domain              |
| Windows Management Instrumentation (WMI) | System information and management    | Domain              |
| File and Printer Sharing (SMB-In)        | Shared Folders and SMB communication | Domain              |
16. Return to Group Policy Management.
17. Navigate to **Forest: corp.test** → **Domains** → **corp.test** → **Corp** → **Computers**.
18. Right-click `Desktops` OU → **Link an Existing GPO...**.
19. Select `Remote Computer Management` → **OK**.

---
## 3 - Configure Firewall Rule Scope

1. Right-click the firewall rule → **Properties**.
2. Open the **Scope** tab.
3. Under **Remote IP address**, select **These IP addresses**.
4. Remove any existing unrestricted address or subnet entries.
5. Click **Add...**.
6. Enter `10.10.10.10` (`DC01`).
7. Click **OK**.
8. Click **Add...**.
9. Enter the IPv4 address of `WIN11-01`.
10. Click **OK** → **Apply** → **OK**.

Repeat the procedure for all newly created inbound firewall rules.

---
## 4 - Verification

### Verify the GPO

1. On `WIN11-01`, open PowerShell as Administrator.
2. Run:

```powershell
gpresult /scope computer /r
```

Expected output:

```text
Applied Group Policy Objects
-----------------------------
    Remote Computer Management
```

### Verify the Firewall Rules

1. On `WIN11-01`, press **Win** + **R**.
2. Type `wf.msc` and press **Enter**.
3. Navigate to: **Monitoring** → **Firewall**.
4. Verify that the configured inbound firewall rules are active.
5. Verify that the rules apply to the Domain profile.
6. Verify that the remote IP address scope contains only the IPv4 addresses of `DC01` and `WIN11-01`.

### Verify Remote Computer Management from DC01

1. On `DC01`, sign in as `jaison-admin@corp.test`.
2. Open **Server Manager** → **Tools** → **Active Directory Users and Computers**.
3. Navigate to: **corp.test** → **Corp** → **Computers** → **Desktops**.
4. Right-click `WIN11-01` → **Manage**.
5. Verify that Computer Management connects to `WIN11-01`.
6. Verify access to the following components:

| Computer Management Component | Expected Result |
| --- | --- |
| Task Scheduler | Accessible |
| Event Viewer | Accessible |
| Shared Folders | Accessible |
| Local Users and Groups | Accessible |
| Disk Management | Accessible |
| Services | Accessible |
| WMI Control | Accessible |

### Verify Remote Computer Management from WIN11-01

1. On `WIN11-01`, sign in as `jaison-admin@corp.test`.
2. Open **Active Directory Users and Computers**.
3. Navigate to: **corp.test** → **Corp** → **Computers** → **Desktops**.
4. Right-click another online desktop computer object → **Manage**.
5. Verify that Computer Management connects to the remote desktop workstation.
6. Verify access to the management components.
