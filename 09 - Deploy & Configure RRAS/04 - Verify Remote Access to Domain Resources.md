### Purpose
Verify that `REMOTE-01` can access internal domain resources through the SSTP VPN connection.

---
## 1. Verify Connectivity Without the VPN

On `REMOTE-01`, disconnect `CORP VPN` and run:

```
Test-NetConnection 10.10.10.10 -Port 445
```

Expected result:

```
TcpTestSucceeded : False
```

---
## 2. Connect to the VPN

1. Open **Settings** → **Network & internet** → **VPN**.
2. Select **CORP VPN** → **Connect**.
3. Authenticate using the authorized domain user account.

---
## 3. Verify Internal Connectivity and DNS Resolution

Open PowerShell and run:

```
Test-NetConnection 10.10.10.10 -Port 445
```

```
Resolve-DnsName DC01.corp.test -Type A
```

```
nltest /dsgetdc:corp.test /force
```

Verify that:

- TCP port 445 is reachable.
- `DC01.corp.test` resolves to `10.10.10.10`.
- `DC01` is successfully discovered as a domain controller.

---
## 4. Authenticate and Access Corporate File Shares

On `REMOTE-01`:

1. Close all File Explorer windows.
2. Open PowerShell **without administrative privileges**.
3. Check for existing SMB connections:

```
net use
```

4. If existing connections to `DC01.corp.test` are listed, disconnect them using their respective UNC paths:

```
net use "\\DC01.corp.test\SysAdmins" /delete
```

5. Authenticate using the authorized domain user's credentials:

```
net use \\DC01.corp.test\SysAdmins /user:CORP\jsmith *
```

6. Enter the domain user's password.
7. Open **File Explorer** and navigate to:

```
\\DC01.corp.test\SysAdmins
```

8. Verify read/write access.
9. Attempt to access an unauthorized shared folder, such as `HR`, and verify that access is denied.


> [!NOTE]
> VPN connectivity does not override existing SMB and NTFS permissions.
> VPN authentication and SMB authentication are separate processes. Use a non-elevated PowerShell session to ensure that SMB authentication occurs in the same security context as File Explorer.

