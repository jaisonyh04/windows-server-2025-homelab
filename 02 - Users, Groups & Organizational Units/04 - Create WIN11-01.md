### Purpose

Deploy the primary Windows 11 client.

---
## VM Configuration

| Hardware     | Configuration                                         |
| ------------ | ----------------------------------------------------- |
| **Chipset**  | Q35                                                   |
| **Firmware** | UEFI / OVMF_CODE.secboot                              |
| **CPU**      | 4 vCPU / host-passthrough                             |
| **RAM**      | 4096 MiB                                              |
| **Disk**     | VirtIO, 120 GiB                                       |
| **Storage**  | Add Hardware/Storage/CDROM device/SATA/virtio-win.iso |
| **Network**  | Virtual network `corp.test`                           |
| **Video**    | Virtio                                                |
| **Display**  | SPICE                                                 |
| **TPM**      | Emulated / 2.0 / CRB                                  |
| **OS**       | Windows 11 Pro                                        |
> [!NOTE]
> During Windows installation, if the virtual disk is not detected, select **Load driver**, browse the VirtIO driver ISO, and load the appropriate storage driver for the configured virtual storage controller.
> The `viostor` driver is used for VirtIO block storage, while `vioscsi` is used for VirtIO SCSI.

---
## 1. Install VirtIO Guest Tools

1. Open File Explorer → `This PC`.
2. Open CD Drive: `virtio-win`.
3. Run `virtio-win-guest-tools.exe`.

---
## 2. Rename PC

1. Press **Win `+` I** → Home → **Rename**.
2. Type: `WIN11-01`.
3. Restart.

---
## 3. Time Zone

1. Press **Win** `+` **I** → Time & language → Date & time.
2. Check and set the time zone correctly.

---
## 4. Verify External IP connectivity

- Run powershell as administrator:

```
ping 1.1.1.1
```


---
## 5. Update Windows

1. Press **Win** `+` **I** → Windows Update.
2. `Check for updates`.
3. Install all applicable updates and restart the PC if required.
4. Check for updates again to verify that no applicable updates remain pending.

---
## 6. Verify Device Manager

- Make sure there are no important devices marked with ⚠️ or `Unknown device`.







