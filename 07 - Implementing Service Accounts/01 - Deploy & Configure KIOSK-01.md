## Purpose
Configure a single-purpose computer to display a specific web page without human intervention.

- Use a service account as login account.
- The account should auto login when computer was rebooted.
- Web browser should startup automatically once logged in and in full screen.
- Set the computer to always be ON.
- Restrict logon for service account.

---
## 1 - Create a Service Account

1. Open *Server Manager* → *Tools* → *Active Directory Users and Computers*.
2. Navigate to `corp.test` → `Corp` → `Service Accounts`.
3. Right-click `Service Accounts` OU → **New** → **User**.
4. Enter:

| Setting         | Value       |
| --------------- | ----------- |
| Firts Name      | Service     |
| Last Name       | Website     |
| User Logon Name | svc_website |
5. Click **Next**.
6. Set the password.
7. Enable `User cannot change password` and `Password never expires`.
8. Click **Next** → **Finish**.
9. Open the account properties and enter the following description:

```
Dedicated service account for automatic logon and website display.
```

---
## 2 - Create a New Client

1. Create a new Windows Pro or Enterprise client.
2. Rename it `KIOSK-01`.
3. Join `KIOSK-01 ` to the active directory domain.
4. On `DC01`, open *Server Manager* → *Tools* → *Active Directory Users and Computers*.
5. Move `KIOSK-01` to `Corp` → `Computers` → `Kiosk`.
6. On `KIOSK-01`, sign-in as `svc_website`.

---
## 3 - Download and Install Sysinternals

1. On `KIOSK-01`, download *Microsoft Sysinternals Autologon*: [sysinternals](https://learn.microsoft.com/en-us/sysinternals/downloads/autologon)
2. Extract the downloaded ZIP file.
3. Right-click `Autologon64.exe` → **Run as administrator**.
4. Accept the license agreement.
5. Enter the following information:

| Setting  | Value             |
| -------- | ----------------- |
| Username | `svc_website`     |
| Domain   | `corp.test`       |
| Password | `<YOUR_PASSWORD>` |
6. Click **Enable**.
7. Restart the computer.
8. Verify that Windows automatically signs in as `CORP\svc_website`.

---
## 4 - Configure the Browser to Display a Specific Website

Perform the following steps while signed in as `CORP\svc_website`.

1. Download and Install Google Chrome.
2. Open Google Chrome.
3. Navigate to: `chrome://settings/onStartup`
4. Select **Open a specific page or set of pages**.
5. Click **Add a new page**.
6. Enter the desired URL: `https://www.microsoft.com`
7. Close and reopen Google Chrome.
8. Verify that the configured website opens automatically.

---
## 5 - Configure Google Chrome to Start in Full-Screen Mode

1. Create a Google Chrome shortcut on the desktop.
2. Right-click the shortcut → **Properties**.
3. Select the **Shortcut** tab.
4. At the end of the **Target** field add `--start-fullscreen`.
5. Example: `"C:\Program Files\Google\Chrome\Application\chrome.exe" --start-fullscreen`
6. Click **Apply** → **OK**.
7. Close and reopen Google Chrome.
8. Verify Google Chrome start in full-screen mode.

---
## 6 - Configure Google Chrome to Launch Automatically at Logon

 1. Press `Win + R`.
2. Enter: 

```
shell:startup
```

3. Click **OK**.
4. Copy the modified Google Chrome shortcut into the Startup folder.
5. Restart `KIOSK-01`.
6. Verify that the service account automatically signs in and Google Chrome launches in full-screen mode.

---
## 7 - Configure Power Management

### Purpose
Prevent the computer and display from entering sleep mode during normal operation.

1. Open **Settings** → **System** → **Power & Sleep** (or **Power**).
2. Configure:

| Setting                         | Value |
| ------------------------------- | ----- |
| When plugged in, turn off after | Never |
| Turn my screen off after        | Never |

5. Restart the computer.
6. Verify that the power settings persist.

---
## 8 - Create the All Employees Security Group

1. Open *Server Manager* → *Tools* → *Active Directory Users and Computers*.
2. Navigate to: `Corp` → `Groups`.
3. Right-click the `Groups` OU.
4. Select **New** → **Group**.
5. Type: `GG_All-Employees`.
6. Set Group scope to `Global` and Group type to `Security` → **OK**.
7. Right-click `GG_All-Employees` → **Properties** → **Members** → **Add**.
8. Add: `GG_HR`, `GG_Finance` and `GG_Operations`.
9. Click **Apply** → **OK**.

---
## 9 - Create a GPO to Restrict Logon Locally

1. On `DC01`, open *Server Manager* → *Tools* → *Group Policy Management*.
2. Navigate to: `Forest: corp.test` → `Domains` → `corp.test`.
3. Right-click `Group Policy Objects` → **New**.
4. Type `Restrict Logon to Service Accounts` → **OK**.
5. Right-click `Restrict Logon to Service Accounts` → **Edit**.
6. Navigate to:

```
Computer Configuration
└── Policies
    └── Windows Settings
        └── Security Settings
            └── Local Policies
                └── User Rights Assignment
```

7. Double-click *Deny log on locally*.
8. Check *Define these policy settings* → **Add User or Group...** → **Browse...**.
9. Add `GG_All-Employees`.
10. Click **OK** → **OK** → **Apply** → **OK**.
11. Return to Group Policy Management.
12. Navigate to: `Forest: corp.tes`t → `Domains` → `corp.test` → `Corp` → `Computers`.
13. Right-click `Computers` OU → **Link an Existing GPO...**.
14. Select `Restrict Logon to Service Accounts` → **OK**.

---
## 10 - Force the GPO on KIOSK-01

1. On `KIOSK-01`, open an elevated PowerShell session: 

```powershell
gpupdate /force
```

2. Verify that the GPO has been applied:

```powershell
gpresult /scope computer /r
```

Example output:

```powershell
RSOP data for  on KIOSK-01 : Logging Mode
------------------------------------------

OS Configuration:            Member Workstation
OS Version:                  10.0.19045
Site Name:                   Default-First-Site-Name
Roaming Profile:
Local Profile:
Connected over a slow link?: No


COMPUTER SETTINGS
------------------
    CN=KIOSK-01,OU=Kiosk,OU=Computers,OU=Corp,DC=corp,DC=test
    Last time Group Policy was applied: 11/29/2026 at 1:24:06 AM
    Group Policy was applied from:      DC01.corp.test
    Group Policy slow link threshold:   500 kbps
    Domain Name:                        CORP
    Domain Type:                        Windows 2008 or later

    Applied Group Policy Objects
    -----------------------------
        Local Admins
        Block Personal Microsoft Accounts
        Restrict Logon to Service Accounts
        Default Domain Policy

    The following GPOs were not applied because they were filtered out
    -------------------------------------------------------------------
        Local Group Policy
            Filtering:  Not Applied (Empty)

    The computer is a part of the following security groups
    -------------------------------------------------------
        BUILTIN\Administrators
        Everyone
        BUILTIN\Users
        NT AUTHORITY\NETWORK
        NT AUTHORITY\Authenticated Users
        This Organization
        KIOSK-01$
        Domain Computers
        Authentication authority asserted identity
        System Mandatory Level
```


