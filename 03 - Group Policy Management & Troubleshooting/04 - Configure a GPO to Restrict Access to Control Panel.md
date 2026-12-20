### Objective

Restrict access to Control Panel and Windows Settings for users in the HR, Finance, and Operations departments, preventing unauthorized changes through these interfaces.

---
## 1. Configure the GPO

1. Open Server Manager → Tools → Group Policy Management.
2. Navigate to: `Forest: corp.test` → `Domains` → `corp.test`.
3. Right-click `Group Policy Objects` → **New**.
4. Type `Restrict Control Panel` and click **OK**.
5. Right-click `Restrict Control Panel` → **Edit**.
6. Navigate to:

```
User Configuration
└── Policies
    └── Administrative Templates
        └── Control Panel
```

7. Double-click *Prohibit access to Control Panel and PC settings*.
8. Select **Enabled**.
9. Click **Apply** → **OK**.
10. Return to Group Policy Management.
11. Navigate to: `Forest: corp.tes`t → `Domains` → `corp.test` → `Corp` → `Users`.
12. Right-click `HR` → **Link an Existing GPO...**.
13. Select `Restrict Control Panel` → **OK**.
14. Right-click `Finance` → **Link an Existing GPO...**.
15. Select `Restrict Control Panel` → **OK**.
16. Right-click `Operations` → **Link an Existing GPO...**.
17. Select `Restrict Control Panel` → **OK**.

---
## 2. Verification

1. On `WIN11-01`, log in as a domain user located in the `HR`, `Finance`, or `Operations` OU.
2. Open PowerShell and run:

```powershell
gpupdate /force
```

3. Verify:

```powershell
gpresult /scope user /r
```

Expected output:

```powershell
 Applied Group Policy Objects
    -----------------------------
        Restrict Control Panel
```

4. Press `Win` + `R`, type `control`, and verify that access is blocked.
5. Press `Win` + `I` (Settings) and verify that access is blocked.
6. Sign out and sign in as `CORP\jsmith`.
7. Verify that Control Panel and Windows Settings remain accessible.

