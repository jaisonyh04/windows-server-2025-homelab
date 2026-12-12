### Purpose

- Configure `WIN11-01` as a dedicated administrative workstation.
- Manage Windows Server remotely from the administrator workstation.

---
### Prerequisites

To use Remote Server Administration Tools, you need the following prerequisites:

1. A computer running one of the following operating systems:

- Windows 10 (October 2018 Cumulative Update or later) Pro or Enterprise editions only.
- Windows 11 Pro or Enterprise editions only.
- Any supported version of Windows Server.

2. Administrative privileges on the computer where RSAT is installed.

3. Appropriate permissions on the remote Windows Server. Administrative privileges may be required for certain operations, while delegated permissions can be sufficient for others.

4. Network connectivity to the remote Windows Server systems you want to manage.

5. `WIN11-01` is joined to `corp.test` and uses `10.10.10.10` for DNS.

---
## 1 - Install RSAT (Remote Server Administration Tools)

1. On `WIN11-01` sign in as `jaison-admin@corp.test`.
2. Go to Settings → System → Optional features → View features → See available features.
3. Search for and install:
- *RSAT: Active Directory Domain Services and Lightweight Directory Services Tools*
- *RSAT: DNS Server Tools*
- *RSAT: Group Policy Management Tools*
- *RSAT: Server Manager*
4. Click **Add**.
5. Wait for the installation to complete and click **Close**.
6. Open **Windows Tools** and verify that Active Directory Users and Computers, DNS, Group Policy Management, and Server Manager are available.

---
## 2 - Verify Remote Management and Firewall Rules on DC01

1. On `DC01`, open *Server Manager* → *Local Server*.
2. Verify that *Remote management* shows `Enabled`.
3. If it is `Disabled`, select the setting and enable it.
4. From PowerShell on `WIN11-01`, run the following command: 

```powershell
Test-WSMan dc01.corp.test
```

Example output:

```powershell
wsmid           : http://schemas.dmtf.org/wbem/wsman/identity/1/wsmanidentity.xsd
ProtocolVersion : http://schemas.dmtf.org/wbem/wsman/1/wsman.xsd
ProductVendor   : Microsoft Corporation
ProductVersion  : OS: 0.0.0 SP: 0.0 Stack: 3.0
```

>A response confirms that `WIN11-01` can reach `DC01`’s WinRM endpoint.

5. On `DC01`, press **Win** `+` **R** → `wf.msc` (*Windows Defender Firewall with Advanced Security*) → **Inbound rules**.
6. Search and enable the following firewall group rules (Domain Profile):
  
  - Windows Remote Management (HTTP-In) 
  - Remote Event Log Management
  - Remote Service Management
  - Remote Volume Management
  - Core Network Diagnostics – ICMP Echo Request (ICMPv4-In)

---
## 3 - Begin Remote Server Administration Using Server Manager

1. On `WIN11-01`, open *Server Manager* → *Manage* → *Add Servers*.
2. Select the **Active Directory** tab.
3. Verify *Location* is set to: `corp`.
4. Click **Find Now** → Select `DC01` and click **→**.
5. Click **OK**.
6. Select **All Servers**.
7. Verify that `DC01` appears with an **Online** status.
8. Right-click `DC01` to access available remote management tools, such as **Computer Management** or **Event Viewer**.
9. Perform future administration from `WIN11-01` instead of signing in directly to `DC01`.



