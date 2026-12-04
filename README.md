<img width="1278" height="863" alt="image" src="https://github.com/user-attachments/assets/b55169e4-9083-4547-a17e-a959bb64e6a7" />

# Windows Server 2025 Homelab

Deployment of a virtualized Windows Server 2025 Homelab with a domain controller and a client on Arch Linux to practice Windows administration and IT support. 

The lab documents domain deployment, user and group administration, workstation management, and troubleshooting from initial diagnosis through resolution checks.

---
## 1. Home Lab Infrastructure

### 1.1 Host Hardware
- **Operating System**: Arch Linux.
- **CPU**: 12th Gen Intel(R) Core(TM) i5-12400F (12) @ 2.50 GHz.
- **GPU**: NVIDIA GeForce RTX 3070.
- **Memory**: 16 G of RAM.

### 1.2 Hypervisor and Virtualization
- KVM / QEMU / libvirt.

### 1.3 Virtual Network
- `corp.test` NAT networking.
- Private subnet: `10.10.10.0/24`.
- DHCP range: `10.10.10.100 – 10.10.10.200`.
- Gateway: `10.10.10.1`.
<img width="799" height="628" alt="image" src="https://github.com/user-attachments/assets/f1df4edc-e473-46b5-8a39-06143ac245da" />

### 1.4 Domain
- Forest: `corp.test`.
- Domain: `corp.test`.
- NetBIOS: `CORP` .

### 1.5 Virtual Machines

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

---

## 2. Tools and Technologies

- **Platforms and virtualization** — Arch Linux with KVM, QEMU, and libvirt hosts Windows Server 2025 (`DC01`) and Windows 11 Pro (`WIN11-01`) on a private NAT network.
- **Active Directory Domain Services (AD DS) and DNS** — Deployed the `corp.test` forest, joined `WIN11-01` to the domain.
- **Active Directory administration** — Managed organizational units, user accounts, and security groups. Documented Help Desk delegation for password resets and account unlocks, plus domain-wide and fine-grained password policies.
- **Group Policy** — Documented workstation policies for mapped drives, local administrator membership, desktop wallpaper, personal Microsoft accounts, Control Panel access, and USB storage.
- **SMB and NTFS** — Managed file-share access through domain-local security groups using the AGDLP model.
- **RSAT and Event Viewer** — Used RSAT on `WIN11-01` for remote administration and Event Viewer to investigate account lockouts and Group Policy issues.
- **Windows Server Backup** — Documented scheduled backups to a dedicated virtual disk and verified successful backup runs.
- **Networking** — Configured a static IPv4 address (`10.10.10.10`) and default gateway (`10.10.10.1`) on `DC01`. Configured `WIN11-01` to use `DC01` as its DNS server and verified forward and reverse DNS lookups with `nslookup`.

---
## 3. Troubleshooting

- **Domain sign-in failures (Tickets 001–004)**: Reproduced an account lockout on `WIN11-01` and tested the temporary-password reset flow. Used Security Event ID 4740 on `DC01` to investigate lockouts and documented recovery and sign-in verification for disabled and expired accounts.
- **[File share access (Ticket 005)](05%20-%20Troubleshooting%20The%20Most%20Common%20Active%20Directory%20Account%20Issues/Ticket%20005.md)**: Configured read access to the Software share for Help Desk and SysAdmins. Used domain-local security groups and NTFS permissions to restrict the Licenses subfolder to SysAdmins, then verified access from `WIN11-01` with accounts from both teams.
- **Group Policy application**: Used gpresult to check applied policies, reviewed OU placement, GPO links, and security filtering, and checked the Group Policy operational log in Event Viewer. |
- **Windows Server Backup failure**: Documented recovery from a backup snap-in error, including schedule reconfiguration and a follow-up backup check.
- **Low disk space on a Windows workstation**: Documented a Help Desk workflow for verifying free space, identifying large files and unused local profiles, and confirming with the user that affected applications work after cleanup.
- **Application not responding (Ticket 007)**: Documented how to troubleshoot Zoom Workplace when it fails to open. The workflow uses Task Manager to end a stuck process, verifies that the app relaunches, and offers the browser client as a temporary workaround.

---
## 4. Learning Resources & Tools

[EastCharmer](https://www.youtube.com/@EastCharmer)

[labitpro](https://labitpro.com/)

[writethedocs](https://www.writethedocs.org/)

[project-docs-guide](https://github.com/kiril4ik/project-docs-guide)

[Obsidian](https://obsidian.md/help/)

[Online Training for Everyone](https://www.youtube.com/watch?v=BTLRQ_PZwp4)

[Microsoft Learn](https://learn.microsoft.com/en-us/)

[ChatGPT](https://chatgpt.com/)

---
## 5. Homelab Architecture

```text
Physical Machine
┌────────────────────────────────────────────────────────────┐
│ 🟦 Arch Linux Host                                         │
│    KVM / QEMU / libvirt                                    │
│                                                            │
│ Virtual Network: corp.test (NAT, 10.10.10.0/24)             │
│ Active Directory Domain: corp.test                         │
│                                                            │
│ 🟪 VM1 - DC01 (10.10.10.10)                                 │
│          Windows Server 2025                              │
│          Domain Controller · AD DS, DNS, SMB File Shares  │
│                                                            │
│ 🟩 VM2 - WIN11-01                                           │
│          Windows 11 Pro                                    │
│          Domain-joined IT Administrator Workstation       │
│                                                            │
│ 🟨 VM3 - KIOSK-01                                           │
│          Kiosk Test Workstation                           │
└────────────────────────────────────────────────────────────┘
```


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
