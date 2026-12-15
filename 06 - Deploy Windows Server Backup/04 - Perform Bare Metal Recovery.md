### Purpose
Perform a **Bare Metal Recovery (BMR)** using Windows Recovery Environment (WinRE) to restore the server, including its operating system, Active Directory Domain Services, DNS, applications and backed-up data.
The backup resides on a separate virtual disk attached to the original `DC01`.

### Lab Environment

|Component|Configuration|
|---|---|
|Server|`DC01`|
|Operating system|Windows Server 2025|
|Active Directory domain|`corp.test`|
|IP address|`10.10.10.10`|
|Hypervisor|KVM / QEMU / libvirt|
|Recovery method|Bare Metal Recovery|
|Backup software|Windows Server Backup|

---
## 1. Verify the Full Server Backup

1. On `DC01`, open PowerShell as Administrator and run:

```
wbadmin get versions
```

2. Verify that the selected backup lists **Bare Metal Recovery** among its available recovery types.
3. Open *Server Manager* → *Tools* → *Windows Server Backup* → *Local Backup*.
4. Verify that the latest Full Server Backup completed successfully.

---
## 2. Prepare the virtual machine

1. Shut down `DC01`.
2. Open *Virtual Machine Manager*.
3. Right-click `DC01` → **Open** → *Show virtual hardware details*.
4. Mount the Windows Server 2025 installation ISO in the CD-ROM device.
5. Ensure that the virtual disk containing the backup remains attached.
6. Navigate to **Boot Options**.
7. Enable the `SATA CD-ROM 1` device and move it above the `virtIO Disk 1`.
8. Click **Apply**.
9. Power on `DC01`.
<img width="1282" height="868" alt="Screenshot_20261214_203325" src="https://github.com/user-attachments/assets/646cea26-96ba-42f0-b9ca-e593b906148a" />

---
## 3. Access Windows Recovery Environment

1. Boot from the Windows Server 2025 installation ISO.
2. Configure the language and keyboard preferences.
3. Select **Repair my PC** → **Next**.
4. Choose Keyboard layout.
5. Select *Troubleshoot* → *System Image Recovery*.
<img width="1278" height="763" alt="Screenshot_20261214_203718" src="https://github.com/user-attachments/assets/4b045585-6865-461b-a2c6-a4969bd812bc" />
<img width="1274" height="767" alt="Screenshot_20261214_203850" src="https://github.com/user-attachments/assets/1d42bd52-d62f-41e3-a1f3-701c67491e76" />

---
## 4. Select the Full Server Backup

1. Expected error: `Windows cannot find a system image in this computer`.
2. Click Cancel → Next.
3. On *Select the location of the backup for the computer you want to restore*, click **Advanced...**.
4. Click **Install a driver**.
5. Navigate to: `virtio-win.iso` → `viostor` → `2k25` → `amd64`.
6. Click **Add Drivers...**.
7. Wait for the driver installation to finish.
8. Select the most recent system image available → **Next**.
9. Enable **Format and repartition disks** if the disk layout needs to be recreated.
10. Click **Exclude disks...** and ensure that the backup storage disk is protected from formatting.

---
## 5. Perform the Full Server Recovery

1. Review the recovery summary.
2. Click **Finish** → **Yes**.
3. Wait for the recovery process to complete.
4. Restart `DC01`.
5. Remove the Windows Server 2025 installation ISO or restore the original boot order.

> [!NOTE]
> Windows Server should now boot into the state captured by the selected backup.

<img width="1276" height="767" alt="Screenshot_20261214_205943" src="https://github.com/user-attachments/assets/36b96fc1-b329-4b2b-9475-0482ee526728" />

