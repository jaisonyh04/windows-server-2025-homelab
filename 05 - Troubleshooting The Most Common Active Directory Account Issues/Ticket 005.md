## User Request
All **IT** Department need access to the Software repository but only **SysAdmins** staff should be able to open the **Licenses** subfolder.

---
## 1 - Configure the Security Groups

1. Open *Server Manager* → *Tools* → *Active Directory Users and Computers*.
2. Navigate to: `corp.test` → `Corp` → `Groups`.
3. Right-click the `Groups` OU → **New** → **Group**.
4. Create the following security groups and configure the memberships shown below.:

| Group Name        | Group Scope  | Group Type | Members                         |
| ----------------- | ------------ | ---------- | ------------------------------- |
| DL_FS_Software_RO | Domain Local | Security   | GG_IT_SysAdmins, GG_IT_HelpDesk |
| DL_FS_Licenses_RO | Domain Local | Security   | GG_IT_SysAdmins                 |

Where:
- **DL** = Domain Local
- **FS** = File Server (resource type)
- **RO** = Read Only

---
## 2 - Configure the Software Share

1. On `DC01`, create the **Software** folder and its **Licenses** subfolder: `C:\Software\Licenses`.
2. Right-click *Software* → *Properties* → *Sharing* → *Advanced Sharing* → *Share this folder* → *Permissions*.
3. Remove Everyone and add `DL_FS_Software_RO` with **Read** permissions.
4. In the same folder **Properties** window, go to the **Security** tab → **Advanced** → **Add** → **Select a principal**.
5. Add `DL_FS_Software_RO` with **Read & execute** permissions.
6. Set **Applies to** to `This folder, subfolders and files`.

---
## 3 - Restrict NTFS Permissions on Licenses

1. Right-click `Licenses` → **Properties → Security → Advanced**.
2. Select **Disable inheritance → Convert inherited permissions into explicit permissions on this object**.
3. Remove the `CORP\DL_FS_Software_RO` entry from `Licenses`. 
4. Keep `SYSTEM` and `Administrators`.
5. Add `CORP\DL_FS_Licenses_RO` with **Read & execute**. 
6. Set **Applies to** to `This folder, subfolders and files`.

---
## 4 - Verify Access from WIN11-01

1. Sign in separately with a standard domain account from each team.
2. Enter both paths directly in File Explorer:  `\\DC01\Software, \\DC01\Software\Licenses`.
3. Verify the expected results:

| Test Account   | `\\DC01\Software`      | `\\DC01\Software\Licenses`     |
| -------------- | ---------------------- | ------------------------------ |
| Help Desk user | Can open the test file | ==🔴Access denied==            |
| SysAdmin user  | Can open the test file | Can open the test license file |

<img width="1277" height="764" alt="Screenshot_20261202_193240" src="https://github.com/user-attachments/assets/7b4e67bd-531c-4467-94c0-11e1c37e5b9d" />
<img width="1276" height="764" alt="Screenshot_20261202_193536" src="https://github.com/user-attachments/assets/c16146bb-23d1-45f3-acbe-92f288dfc3bb" />
