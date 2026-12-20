### Purpose
Prevent desktop workstations from automatically turning off their displays and session locking due to inactivity.

---
## 1. Disable Automatic Display Timeout

1. Open *Server Manager* → *Tools* → *Group Policy Management*.
2. Navigate to `Forest: corp.test` → `Domains` → `corp.test `→` Corp` → `Computers` → `Desktops`.
3. Right-click `Desktops` and select **Create a GPO in this domain, and Link it here...**.
4. Type: `Desktop Power Management`.
5. Right-click the newly created GPO and select **Edit**.
6. Navigate to: *Computer Configuration* → *Policies* → *Administrative Templates* → *System* → *Power Management* → *Video and Display Settings*.
7. Open *Turn off the display (plugged in)*.
8. Configure the following settings:

```
Enabled
Turn Off the Display (seconds): 0
```

9. Click **Apply** → **OK**.

---
## 2. Disable Automatic Sleep and Hibernation

1. Edit the `Desktop Power Management` GPO.
2. Navigate to: *Computer Configuration* → *Policies* → *Administrative Templates* → *System* → *Power Management* → *Sleep Settings*.
3. Configure the following policies:

| Policy                                            | State   | Value     |
| ------------------------------------------------- | ------- | --------- |
| Specify the system hibernate timeout (plugged in) | Enabled | 0 seconds |
| Specify the system sleep timeout (plugged in)     | Enabled | 0 seconds |
| Specify the unattended sleep timeout (plugged in) | Enabled | 0 seconds |

---
## 3. Disable Automatic Screen Locking

1. Edit the `Desktop Power Management` GPO.
2. Navigate to: *Computer Configuration* → *Policies* → *Windows Settings* → *Security Settings* → *Local Policies* → *Security Options*.
3. Open **Interactive logon: Machine inactivity limit**.
4. Select **Define this policy setting**.
5. Set **Machine will be locked after** to `0` seconds.
6. Click **Apply** → **OK**.

---
## 4. Verification

1. On `WIN11-01`, log in using a domain account.
2. Open PowerShell and run:

```powershell
gpupdate /force
```

3. Verify:

```powershell
gpresult /scope computer /r
```

Expected output:

```powershell
 Applied Group Policy Objects
    -----------------------------
        Desktop Power Management
```


