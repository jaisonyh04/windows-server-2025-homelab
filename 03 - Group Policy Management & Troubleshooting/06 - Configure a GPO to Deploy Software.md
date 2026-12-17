### Objective
Automatically deploy 7-Zip (64-bit) to domain-joined workstations using Group Policy Software Installation (GPSI).

---
## 1 - Prepare the software distribution point

1. On `DC01`, create the following folder:

```text
C:\Software Deployment
```

2. Download the `64-bit Windows x64 MSI installer` from [7-Zip](https://www.7-zip.org/download.html).
3. Copy the installer to `C:\Software Deployment`.
<img width="1277" height="766" alt="Screenshot_20261216_194850" src="https://github.com/user-attachments/assets/c6cdb9d4-f08d-45cb-87ef-2485dd501e27" />


---
## 2 - Configure SMB share permissions

1. Right-click the `Software Deployment` folder → **Properties** → **Sharing** → **Advanced Sharing...**.
2. Select **Share this folder**.
3. Set the share name to `Software Deployment`.
4. Click **Permissions**.
5. Remove `Everyone`.
6. Add the following security groups and configure their permissions:

| Security Group | Share Permissions |
| -------------- | ----------------- |
| Domain Admins | Full Control |
| Domain Computers | Read |
7. Click **OK** → **OK**.

---
## 3 - Configure NTFS permissions

1. In the folder properties window, navigate to **Security** → **Edit...** → **Add...**.
2. Enter `Domain Computers`.
3. Click **Check Names** → **OK**.
4. Grant the following permissions:

- **Read & execute**
- **List folder contents**
- **Read**

5. Verify that `SYSTEM` and authorized administrators retain **Full control**.
6. Verify that standard users and computer accounts do not have write permissions.
7. Click **Apply** → **OK**.

The installation package should be accessible through the following UNC path:

```text
\\DC01.corp.test\Software Deployment\7z2606-x64.msi
```

> [!NOTE]
> Computer-based software deployment runs under the SYSTEM account. Domain-joined workstations authenticate to the SMB share using their computer accounts.
>
> Both SMB and NTFS permissions must allow the computer accounts to read the installation package.

---
## 4 - Configure the GPO

1. On `DC01`, open **Server Manager** → **Tools** → **Group Policy Management**.
2. Navigate to **Forest: corp.test** → **Domains** → **corp.test** → **Corp** → **Computers**.
3. Right-click the **Desktops** OU → **Create a GPO in this domain, and Link it here...**.
4. Type `Deploy 7-Zip` and click **OK**.
5. Right-click **Deploy 7-Zip** → **Edit**.
6. Navigate to **Computer Configuration** → **Policies** → **Software Settings** → **Software installation**.
7. Right-click **Software installation** → **New** → **Package...**.
8. Enter the following UNC path:

```text
\\DC01.corp.test\Software Deployment\7z2606-x64.msi
```

9. Click **Open**.
10. Select **Assigned**.
11. Click **OK**.
12. Verify that 7-Zip appears in the software installation list.

> [!IMPORTANT]
> Always use the full UNC path when adding an installation package. Do not use a local filesystem path or a mapped network drive.

---
## 5 - Apply the GPO

1. On `WIN11-01`, sign in using `jaison-admin@corp.test`.
2. Open PowerShell as Administrator and run:

```powershell
gpupdate /force
```

3. Restart the workstation.

> [!NOTE]
> Computer-assigned software is automatically installed during computer startup and is available to all users of the workstation. An additional restart may be required.

---
## 6 - Verification

1. On `WIN11-01`, sign in using a domain administrative account.
2. Open PowerShell as Administrator and run:

```powershell
gpresult /scope computer /r
```

Expected output:

```text
Applied Group Policy Objects
-----------------------------
    Deploy 7-Zip
```

3. Navigate to **Settings** → **Apps** → **Installed apps**.
4. Verify that 7-Zip is installed.
<img width="1267" height="765" alt="Screenshot_20261216_194526" src="https://github.com/user-attachments/assets/8f3809d3-546e-48e8-aab0-974fee6e09fc" />

---
## 7 - Troubleshooting
If software deployment fails because network connectivity is unavailable during startup:

1. Edit the `Deploy 7-Zip` GPO.
2. Navigate to **Computer Configuration** → **Policies** → **Administrative Templates** → **System** → **Logon**.
3. Double-click **Always wait for the network at computer startup and logon**.
4. Select **Enabled**.
5. Click **Apply** → **OK**.
6. Refresh Group Policy and restart the workstation.


> [!IMPORTANT]
> Do not overwrite an existing MSI package with a newer version. Store new versions separately and configure software upgrades through Group Policy.

---
## References

- [Microsoft Learn - Use Group Policy to remotely install software](https://learn.microsoft.com/en-us/troubleshoot/windows-server/group-policy/use-group-policy-to-install-software)
- [7-Zip - Official Download Page](https://www.7-zip.org/download.html)
