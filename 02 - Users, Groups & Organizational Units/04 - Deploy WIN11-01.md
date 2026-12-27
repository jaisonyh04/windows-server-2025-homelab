### Purpose

Deploy the primary Windows 11 client.

---
## 1. Configure and Deploy the Virtual Machine

| Hardware     | Configuration                                           |
| ------------ | ------------------------------------------------------- |
| **Chipset**  | Q35                                                     |
| **Firmware** | UEFI / OVMF_CODE.secboot                                |
| **CPU**      | 4 vCPU / host-passthrough                               |
| **RAM**      | 4096 MB                                                 |
| **Disk**     | VirtIO, 68 GB                                           |
| **Storage**  | Add Hardware/Storage/CDROM device/SATA/`virtio-win.iso` |
| **Network**  | VirtIO / Virtual network `vnet-corp`                    |
| **Video**    | QXL                                                     |
| **Display**  | SPICE                                                   |
| **TPM**      | Emulated / CRB / 2.0                                    |
| **OS**       | Windows 11 Pro                                          |
> [!important]
> During Windows installation, if the disk or network adapter is not detected, select **Load driver** and browse the VirtIO driver ISO.
> - **VirtIO Block:** `viostor\w11\amd64`
> - **VirtIO Network:** `NetKVM\w11\amd64`

---
## 2. Install VirtIO Guest Tools

1. Open File Explorer → `This PC`.
2. Open CD Drive: `virtio-win`.
3. Run `virtio-win-guest-tools.exe`.

---
## 3. Rename PC

1. Press **Win `+` I** → Home → **Rename**.
2. Type: `WIN11-01`.
3. Restart.
4. After restart, Press `Win + R` → `cmd`.
5. Enter: `hostname`.
6. Expected result: `WIN11-01`.

---
## 4. Time Zone

1. Press **Win** `+` **I** → Time & language → Date & time.
2. Check and set the time zone correctly.

---
## 5. Verify Network Connectivity

- Open powershell as administrator and run:

```powershell
Test-NetConnection 1.1.1.1 -Port 443
```

Example output:

```powershell
ComputerName     : 1.1.1.1 
RemoteAddress    : 1.1.1.1                                         
RemotePort       : 443
InterfaceAlias   : vnet-corp
SourceAddress    : 10.10.10.100
TcpTestSucceeded : True
```

---
## 6. Update Windows

1. Press **Win** `+` **I** → Windows Update.
2. `Check for updates`.
3. Install all applicable updates and restart the PC if required.
4. Check for updates again to verify that no applicable updates remain pending.

---
## 7. Verify Device Manager

1. Right-click **Start** → **Device Manager**.
2. Make sure there are no important devices marked with ⚠️ or `Unknown device`.






