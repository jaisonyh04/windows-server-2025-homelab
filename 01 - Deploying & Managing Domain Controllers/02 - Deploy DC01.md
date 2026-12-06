### Purpose

Deploy and prepare `DC01` for its future role as the primary Domain Controller.

---
## 1 - Configure and Deploy the Virtual Machine

| Hardware     | Configuration                                                |
| ------------ | ------------------------------------------------------------ |
| **Chipset**  | Q35                                                          |
| **Firmware** | UEFI / OVMF_CODE.secboot                                     |
| **CPU**      | 4 vCPU/host-passthrough                                      |
| **RAM**      | 6144 MiB                                                     |
| **Disk**     | VirtIO, 120 GiB                                              |
| **Storage**  | Add Hardware/Storage/CDROM device/SATA/virtio-win.iso        |
| **Network**  | Virtual network `corp.test`                                  |
| **Video**    | Virtio                                                       |
| **Display**  | SPICE                                                        |
| **TPM**      | No                                                           |
| **OS**       | Windows Server 2025 Standard Evaluation (Desktop Experience) |

> [!NOTE]
> During Windows Server installation, if the virtual disk is not detected, select **Load driver**, browse the VirtIO driver ISO, and load the appropriate storage driver for the configured virtual storage controller.
> The `viostor` driver is used for VirtIO block storage, while `vioscsi` is used for VirtIO SCSI.

---
## 2 - Install VirtIO Guest Tools

1. Open File Explorer → `This PC`.
2. Open CD Drive: `virtio-win`.
3. Run `virtio-win-guest-tools.exe`.

---
## 3 - Rename the Server

1. Press **Win `+` I** → **Home** → **Rename**.
2. Type: `DC01`.
3. Restart.
4. After restart, Press `Win + R` → `cmd`.
5. Enter: `hostname`.
6. Expected result: `DC01`.

---
## 4 - Verify Time Zone

1. Press **Win** `+` **I** → Time & language → Date & time.
2. Check and set the time zone correctly.

---
## 5 - Verify External IP connectivity

- Run powershell as administrator:

```powershell
ping 1.1.1.1
```

Example output:

```powershell
Pinging 1.1.1.1 with 32 bytes of data:
Reply from 1.1.1.1: bytes=32 time=2ms TTL=56
Reply from 1.1.1.1: bytes=32 time=2ms TTL=56
Reply from 1.1.1.1: bytes=32 time=2ms TTL=56
Reply from 1.1.1.1: bytes=32 time=2ms TTL=56

Ping statistics for 1.1.1.1:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 2ms, Maximum = 2ms, Average = 2ms
```

---
## 6 - Update Windows

1. Press **Win** `+` **I** → Windows Update.
2. `Check for updates`.
3. Install all applicable updates and restart the Server if required.
4. Check for updates again to verify that no applicable updates remain pending.

---
## 7 - Verify Device Manager

- Make sure there are no important devices marked with ⚠️ or `Unknown device`.





