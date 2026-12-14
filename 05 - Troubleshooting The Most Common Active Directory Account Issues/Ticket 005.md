### Scenario
A user reports being unable to sign in to `WIN11-01` using their domain credentials. 

Windows displays the following error:

> The security database on the server does not have a computer account for this workstation trust relationship.

Investigate the cause, restore the workstation's domain trust relationship, and verify that domain authentication works correctly.
<img width="1277" height="767" alt="Screenshot_20261213_234546" src="https://github.com/user-attachments/assets/73584cee-3440-4916-bb20-09c657abc024" />

---
## 1. Simulate the Trust Relationship Failure

1. Open *Server Manager* → *Tools* → *Active Directory Users and Computers*.
2. Navigate to `corp.test` → `Corp` → `Computers` → `Desktops`.
3. Right-click `WIN11-01` → **Delete**.


> [!NOTE]
> The workstation remains domain-joined locally, but its computer account no longer exists in Active Directory.

---
## 2. Reproduce the Authentication Failure

1. Restart `WIN11-01`.
2. Select **Other user**.
3. Attempt to sign in using a valid domain account.
4. Expected error: *The security database on the server does not have a computer account for this workstation trust relationship*.

---
## 3. Diagnose the Trust Relationship Failure

1. On `WIN11-01`, sign in using `.\jaison` and open Windows PowerShell as Administrator.
2. Verify DNS configuration and domain controller discovery:

```powershell
ipconfig /all
nltest /dsgetdc:corp.test
```

3. Confirm that:
- The DNS server is `10.10.10.10`.
- `DC01.corp.test` is discovered successfully.

4. Verify the domain trust relationship:

```powershell
Test-ComputerSecureChannel -Verbose
```

Expected result: 

```powershell
VERBOSE: Performing the operation "Test-ComputerSecureChannel" on target "WIN11-01".
False
VERBOSE: The secure channel between the local computer and the domain corp.test is broken.
```


> [!NOTE]
>`.\jaison` is the local administrator account created during the initial Windows setup (OOBE).
> 
> Typically, during a Windows installation:
> - A local account is created; in this case, `jaison`.
> - A password is set.
> - The account is added to the local Administrators group.

---
## 4. Undomain the workstation

1. Open: *Settings* → *System* → *About* → **Domain or workgroup**.
2. Click **Change...**.
3. Under *Member of*, select *Workgroup*.
4. Enter: `WORKGROUP`.
5. Click **OK** → **OK**.
6. Provide administrative credentials: 

```
Username: jaison-admin@corp.test
Password: <ADM_PASSWORD>
```

7. Expected: `Welcome to the WORKGROUP workgroup`.
8. Restart.

---
## 5. Rejoin the workstation to the domain

1. Sign in using `.\jaison`.
2. Open: *Settings* → *System* → *About* → **Domain or workgroup**.
3. Click **Change...**.
4. Under *Member of*, Select *Domain*.
5. Enter: `corp.test`.
6. Click **OK**.
7. Provide administrative credentials: 

```
Username: jaison-admin@corp.test
Password: <ADM_PASSWORD>
```

8. Expected: `Welcome to the corp.test domain`.
9. Restart.


> [!important]
> A broken domain trust relationship may also occur when the computer object still exists in Active Directory, for example, due to a machine account password mismatch. Being disconnected from the domain for an extended period does not, by itself, break the trust relationship.
> 
> Before rejoining the workstation to the domain, verify whether its computer account exists in **Active Directory Users and Computers**. If it exists, attempt to repair the secure channel or reuse the existing computer account. Delete the object only if necessary, as deletion removes its SID, group memberships, and associated attributes.
> 
> **Deleting the existing computer object is not a mandatory prerequisite for rejoining the domain.**

---
## 6. Verify the Resolution

1. On `WIN11-01`, sign in as `jaison-admin@corp.test`.
2. Open PowerShell as Administrator and run:

```powershell
Test-ComputerSecureChannel -Verbose
```

Expected result:

```powershell
VERBOSE: Performing the operation "Test-ComputerSecureChannel" on target "WIN11-01".
True
VERBOSE: The secure channel between the local computer and the domain corp.test is in good condition.
```

3. On `DC01`, open *Server Manager* → *Tools* → *Active Directory Users and Computers*.
4. Navigate to: `corp.test` → `Computers` (This is the default container).
5. Move `WIN11-01`  to the correct OU (`corp.test` → `Corp` → `Computers` → `Desktops`).
6. Refresh Group Policy:

```powershell
gpupdate /force
```

