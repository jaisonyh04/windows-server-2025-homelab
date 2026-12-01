<img width="1276" height="862" alt="image" src="https://github.com/user-attachments/assets/63f0d43a-1bd8-4925-8058-036fee13335a" />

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

---
## 3. Troubleshooting

- **Domain sign-in failures**: Documented four simulated Help Desk tickets covering account lockout, recurring lockout, disabled accounts, and expired accounts. Used Security Event ID 4740 to trace recurring lockouts and documented how to verify sign-in after remediation.
- **Group Policy application**: Used gpresult to check applied policies, reviewed OU placement, GPO links, and security filtering, and checked the Group Policy operational log in Event Viewer. |
- **Windows Server Backup failure**: Documented recovery from a backup snap-in error, including schedule reconfiguration and a follow-up backup check.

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
