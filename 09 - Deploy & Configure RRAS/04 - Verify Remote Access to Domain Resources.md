### Purpose
Verify that `WIN11-02` can access internal domain resources through the SSTP VPN connection.

---
## 1. Verify Connectivity Without the VPN

On `WIN11-02`, disconnect `CORP VPN` and run:

```powershell
Test-NetConnection 10.10.10.10 -Port 445
```

Expected result:

```powershell
TcpTestSucceeded : False
```

```powershell
Test-NetConnection 192.168.122.10 -Port 445
```

Expected result:

```powershell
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
## 4. Verify Remote Access to Domain Resources

On `WIN11-02`, while signed in as `CORP\jsmith` and connected to `CORP VPN`:

1. Open **File Explorer** → **This PC**.
2. Open the departmental mapped network drive `P:`.
3. Verify read/write access to the `SysAdmins` shared folder.
4. Navigate to `\\DC01.corp.test\HR`.
5. Verify that access is denied.

> [!NOTE]
> Domain-joined computers can use the signed-in user's domain credentials to authenticate to corporate resources without requiring separate SMB credentials.