<img width="1536" height="1024" alt="windowsserver2025" src="https://github.com/user-attachments/assets/348490b0-ca13-4bc9-a855-bf0ffeaa1913" />


# Windows Server 2025 Homelab

### Purpose
Deployment of a virtualized Windows Server 2025 Homelab on Arch Linux to practice Windows administration and IT support. 

---
## 1. Tools and Technologies

### Virtualization
- Arch Linux  with KVM / QEMU / libvirt.

### Active Directory Domain Services (AD DS) and DNS
 - Deployed the `corp.test` forest, joined `WIN11-01` to the domain.

### Active Directory administration
- Managed organizational units, user accounts, and security groups. 
- Documented Help Desk delegation for password resets and account unlocks, plus domain-wide and fine-grained password policies.

### Group Policy
- Documented workstation policies for mapped drives, desktop wallpaper, personal Microsoft accounts, Control Panel access, USB storage and Software deployment.

### Windows LAPS
- Used Group Policy to automatically rotate built-in local Administrator passwords and back them up to Active Directory in encrypted form.
- Verified that a Domain Admin could retrieve the managed password for `WIN11-01`.

### SMB and NTFS
- Managed file-share access through domain-local security groups using the AGDLP model.

### RSAT and Event Viewer
- Used RSAT on `WIN11-01` for remote administration and Event Viewer to investigate account lockouts and Group Policy issues.

### Windows Server Backup
- Documented scheduled backups to a dedicated virtual disk, verified successful backup runs.
- Performed a Bare Metal Recovery using Windows Recovery Environment (WinRE) to restore the server.

### Basic Networking 
- Configured a static IPv4 address (`10.10.10.10`) and default gateway (`10.10.10.1`) on `DC01`. 
- Configured `WIN11-01` to use DC01 as its DNS server and verified forward and reverse DNS lookups with nslookup.

### Infrastructure monitoring 
- Used Zabbix Server on Ubuntu Server (`ZABBIX01`) to monitor `DC01` through Zabbix Agent. 
- PostgreSQL stores monitoring data, and Apache serves the Zabbix web interface.

### Always On VPN
- Deployed a certificate-based IKEv2 user tunnel with RRAS, NPS, and AD CS. 
- Used Group Policy to provision the VPN profile and enroll user certificates automatically.

---
## 2. Troubleshooting

### Domain sign-in failures
1. Troubleshot five simulated Help Desk tickets covering account lockout, recurring account lockout, disabled accounts, expired accounts, and broken workstation domain trust relationships. 
2. Used Security `Event ID 4740` to trace recurring lockouts and documented how to verify sign-in after remediation.

 - [Ticket 001 — Account lockout](05%20-%20Troubleshooting%20The%20Most%20Common%20Active%20Directory%20Account%20Issues/Ticket%20001.md)
 - [Ticket 002 — Recurring account lockout](05%20-%20Troubleshooting%20The%20Most%20Common%20Active%20Directory%20Account%20Issues/Ticket%20002.md)
 - [Ticket 003 — Disabled account](05%20-%20Troubleshooting%20The%20Most%20Common%20Active%20Directory%20Account%20Issues/Ticket%20003.md)
 - [Ticket 004 — Expired account](05%20-%20Troubleshooting%20The%20Most%20Common%20Active%20Directory%20Account%20Issues/Ticket%20004.md)
 - [Ticket 005 — Broken workstation domain trust](05%20-%20Troubleshooting%20The%20Most%20Common%20Active%20Directory%20Account%20Issues/Ticket%20005.md)

### Group Policy application
1. Used gpresult to check applied policies, reviewed OU placement, GPO links, and security filtering, and checked the Group Policy operational log in Event Viewer.

- [Basic Group Policy troubleshooting](03%20-%20Group%20Policy%20Management%20%26%20Troubleshooting/10%20-%20Basic%20Group%20Policy%20Troubleshooting.md)

### Windows Server Backup failure
1. Troubleshot a backup snap-in error on `DC01`. Reconfigured the backup schedule, and verified that a subsequent backup completed successfully.

- [Troubleshooting Windows Server Backup failure](06%20-%20Deploy%20Windows%20Server%20Backup/03%20-%20Troubleshooting%20Windows%20Server%20Backup%20Failure.md)

### Share and NTFS Permissions
1. Configured read-only access to the Software share for Help Desk and SysAdmins. 
2. Used NTFS permissions to restrict the Licenses subfolder to SysAdmins. 
3. Verified from `WIN11-01` that both teams could open files in Software and that Help Desk received Access denied when opening Licenses.

- [Ticket 006 — Shared folder and NTFS permissions](05%20-%20Troubleshooting%20The%20Most%20Common%20Active%20Directory%20Account%20Issues/Ticket%20006.md)

### Always On VPN connection
1. Verified that `VPN01` advertised the intended IKEv2 server certificate and confirmed that `WIN11-02` connected automatically from the external test network.

- [Verify and troubleshoot Always On VPN](09%20-%20Deploy%20Always%20On%20VPN/07%20-%20Verify%20%26%20Troubleshoot%20Always%20On%20VPN.md)

---
## 3. Home Lab Infrastructure

### Host Hardware
- **Operating System**: Arch Linux.
- **CPU**: 12th Gen Intel(R) Core(TM) i5-12400F (12) @ 2.50 GHz.
- **GPU**: NVIDIA GeForce RTX 3070.
- **Memory**: 16 G of RAM.

### Hypervisor and Virtualization
- KVM / QEMU / libvirt.

### Virtual Network
- Virtual network name: `vnet-corp`.
- Private subnet: `10.10.10.0/24`.
- DHCP range: `10.10.10.100 – 10.10.10.200`.
- Gateway: `10.10.10.1`.
- External VPN test network: `default` (NAT, `192.168.122.0/24`).

<img width="803" height="629" alt="Screenshot_20261211_022044" src="https://github.com/user-attachments/assets/4ca8b3d3-c930-4792-9749-9b82a2c24e86" />

### Domain
- Forest: `corp.test`.
- Domain: `corp.test`.
- NetBIOS: `CORP` .

### Virtual Machines

#### DC01
- Windows Server 2025 Standard Evaluation (Desktop Experience).
- Domain Controller.
- DNS.
- Active Directory Domain Services.
- SMB File Server.
- IP address: `10.10.10.10`.
- Subnet mask: `255.255.255.0`.
- DefaultGateway: `10.10.10.1`.
- Preferred DNS server: `10.10.10.10`.

<img width="1279" height="864" alt="image" src="https://github.com/user-attachments/assets/76677e2e-def9-4fdb-aaae-067174473c8e" />

#### WIN11-01
- Windows 11 Pro.
- Domain Client / IT Administrator Workstation.
- Preferred DNS server: `10.10.10.10`.

<img width="1279" height="865" alt="image" src="https://github.com/user-attachments/assets/d01aa991-9a92-48f2-9f9b-7ac9a4082072" />

#### KIOSK-01
- Windows 10 Pro.
- Kiosk Test Workstation.
- Preferred DNS server: `10.10.10.10`.
<img width="1277" height="864" alt="image" src="https://github.com/user-attachments/assets/2cb33f1d-ac41-4766-bccd-64547ac437ef" />


#### ZABBIX01
- Ubuntu Server 26.04.1 LTS.
- Zabbix Server for infrastructure monitoring.
- PostgreSQL database.
- Apache web server for the Zabbix frontend.
- IP address: `10.10.10.20`.
- Monitored host: `DC01` via Zabbix Agent.
<img width="1276" height="862" alt="image" src="https://github.com/user-attachments/assets/03bff946-09d5-4d1f-80c5-5a7595c90c67" />


#### VPN01
- Windows Server 2022 Standard Evaluation (Desktop Experience).
- Hosts RRAS, NPS, and AD CS for Always On VPN.
- Internal IP address: `10.10.10.40` on `vnet-corp`.
- External IP address: `192.168.122.40` on `default`.
<img width="1286" height="868" alt="VPN01" src="https://github.com/user-attachments/assets/d3349c7a-5436-409c-8996-d788088df55d" />

#### WIN11-02
- Windows 11 Pro.
- Domain-joined corporate laptop for remote access testing.
- Receives its VPN profile and user certificate through Group Policy.
<img width="1286" height="868" alt="WIN11-02" src="https://github.com/user-attachments/assets/086f52ed-d493-406e-8d8d-c0d3752bed50" />


---
## 4. Homelab Architecture

```
Physical Machine
┌────────────────────────────────────────────────────────────────┐
│ OS: Arch Linux                                                 │
│ CPU: Intel Core i5-12400F (6 cores / 12 threads)                 │
│ GPU: NVIDIA GeForce RTX 3070 (8 GB VRAM)                         │
│ RAM: 16 GB                                                     │
│ Virtualization: KVM / QEMU / libvirt                            │
│                                                                │
│ Corporate Network: vnet-corp (NAT, 10.10.10.0/24)                │
│ External Test Network: default (NAT, 192.168.122.0/24)           │
│ Active Directory Domain: corp.test                             │
│                                                                │
│ VM1 - DC01 (10.10.10.10)                                        │
│       Windows Server 2025                                      │
│       Domain Controller · AD DS, DNS, SMB File Shares          │
│       Zabbix Agent                                             │
│                                                                │
│ VM2 - WIN11-01                                                  │
│       Windows 11 Pro                                           │
│       Domain-joined IT Administrator Workstation               │
│                                                                │
│ VM3 - KIOSK-01                                                  │
│       Windows 10 Pro                                           │
│       Kiosk Test Workstation                                   │
│                                                                │
│ VM4 - ZABBIX01 (10.10.10.20)                                    │
│       Ubuntu Server 26.04.1 LTS                                 │
│       Zabbix Server · PostgreSQL · Apache                      │
│       Monitors DC01 through Zabbix Agent                       │
│                                                                │
│ VM5 - VPN01                                                    │
│       Windows Server 2022                                      │
│       Always On VPN Server · RRAS, NPS, AD CS                   │
│       Internal NIC: 10.10.10.40 on vnet-corp                    │
│       External NIC: 192.168.122.40 on default                   │
│                                                                │
│ VM6 - WIN11-02                                                  │
│       Windows 11 Pro                                           │
│       Domain-joined corporate laptop                          │
│       Uses default during remote access testing                │
│       Connects to VPN01 through an IKEv2 user tunnel           │
└────────────────────────────────────────────────────────────────┘
```


---
## 5. Learning Resources & Tools

[EastCharmer](https://www.youtube.com/@EastCharmer)

[labitpro](https://labitpro.com/)

[writethedocs](https://www.writethedocs.org/)

[project-docs-guide](https://github.com/kiril4ik/project-docs-guide)

[Obsidian](https://obsidian.md/help/)

[Online Training for Everyone](https://www.youtube.com/watch?v=BTLRQ_PZwp4)

[Microsoft Learn](https://learn.microsoft.com/en-us/)

[ChatGPT](https://chatgpt.com/)

---
## 6. Technical Documentation Workflow
```text
                 Obsidian
          Technical Documentation
                    │
                    ▼
           Local Git Repository
            Version Control             
                    │
                    │ git push / git pull
                    ▼
                  GitHub
            Remote Repository
                    │
                    ▼
                  ChatGPT
       Technical Review & Validation
```
