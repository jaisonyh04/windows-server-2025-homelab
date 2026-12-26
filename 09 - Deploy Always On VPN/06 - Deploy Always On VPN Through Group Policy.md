### Purpose
Deploy a Microsoft Always On VPN user tunnel automatically to corporate laptops through Group Policy.

---
## 1. Create the Always On VPN Profile

1. On `DC01`, open Notepad as administrator. and paste the following PowerShell script:

```powershell
$ErrorActionPreference = 'Stop'

$ProfileName = 'Corporate VPN'
$ProfileId = [Uri]::EscapeDataString($ProfileName)
$Namespace = 'root\cimv2\mdm\dmmap'
$ClassName = 'MDM_VPNv2_01'

# Identify the signed-in corporate user
$LoggedOnUser = (Get-CimInstance Win32_ComputerSystem).UserName

if ($LoggedOnUser -notlike 'CORP\*') {
    return
}

$Username = ($LoggedOnUser -split '\\', 2)[1]

# Load Active Directory account management
Add-Type -AssemblyName System.DirectoryServices.AccountManagement

$Context = [System.DirectoryServices.AccountManagement.PrincipalContext]::new(
    'Domain', 'corp.test'
)

$User = [System.DirectoryServices.AccountManagement.UserPrincipal]::FindByIdentity(
    $Context, 'SamAccountName', $Username
)

$Group = [System.DirectoryServices.AccountManagement.GroupPrincipal]::FindByIdentity(
    $Context, 'SamAccountName', 'GG_VPN_Users'
)

# Restrict deployment to authorized VPN users
if (-not $User -or -not $Group -or -not $User.IsMemberOf($Group)) {
    return
}

$UserSid = $User.Sid.Value

# Define the Always On VPN profile
$ProfileXML = @'
<VPNProfile>
    <RememberCredentials>true</RememberCredentials>
    <AlwaysOn>true</AlwaysOn>
    <DnsSuffix>corp.test</DnsSuffix>
    <TrustedNetworkDetection>corp.test</TrustedNetworkDetection>
    <DeviceTunnel>false</DeviceTunnel>

    <DomainNameInformation>
        <DomainName>.corp.test</DomainName>
        <DnsServers>10.10.10.10</DnsServers>
        <Persistent>false</Persistent>
    </DomainNameInformation>

    <NativeProfile>
        <Servers>vpn.corp.test</Servers>
        <RoutingPolicyType>SplitTunnel</RoutingPolicyType>
        <NativeProtocolType>IKEv2</NativeProtocolType>
        <DisableClassBasedDefaultRoute>true</DisableClassBasedDefaultRoute>

        <CryptographySuite>
            <AuthenticationTransformConstants>SHA256128</AuthenticationTransformConstants>
            <CipherTransformConstants>AES128</CipherTransformConstants>
            <PfsGroup>PFS2048</PfsGroup>
            <DHGroup>Group14</DHGroup>
            <IntegrityCheckMethod>SHA256</IntegrityCheckMethod>
            <EncryptionMethod>AES128</EncryptionMethod>
        </CryptographySuite>

        <Authentication>
            <UserMethod>Eap</UserMethod>
            <Eap>
                <Configuration>
                    <EapHostConfig xmlns="http://www.microsoft.com/provisioning/EapHostConfig">
                        <EapMethod>
                            <Type xmlns="http://www.microsoft.com/provisioning/EapCommon">13</Type>
                            <VendorId xmlns="http://www.microsoft.com/provisioning/EapCommon">0</VendorId>
                            <VendorType xmlns="http://www.microsoft.com/provisioning/EapCommon">0</VendorType>
                            <AuthorId xmlns="http://www.microsoft.com/provisioning/EapCommon">0</AuthorId>
                        </EapMethod>
                        <Config>
                            <Eap xmlns="http://www.microsoft.com/provisioning/BaseEapConnectionPropertiesV1">
                                <Type>13</Type>
                                <EapType xmlns="http://www.microsoft.com/provisioning/EapTlsConnectionPropertiesV1">
                                    <CredentialsSource>
                                        <CertificateStore>
                                            <SimpleCertSelection>true</SimpleCertSelection>
                                        </CertificateStore>
                                    </CredentialsSource>
                                    <ServerValidation>
                                        <DisableUserPromptForServerValidation>true</DisableUserPromptForServerValidation>
                                        <ServerNames>vpn01.corp.test</ServerNames>
                                        <TrustedRootCA>d4 f7 cd db fd 01 87 71 80 18 21 39 61 34 ea a1 fe ff b4 2e</TrustedRootCA>
                                    </ServerValidation>
                                    <DifferentUsername>false</DifferentUsername>
                                    <PerformServerValidation xmlns="http://www.microsoft.com/provisioning/EapTlsConnectionPropertiesV2">true</PerformServerValidation>
                                    <AcceptServerName xmlns="http://www.microsoft.com/provisioning/EapTlsConnectionPropertiesV2">true</AcceptServerName>
                                </EapType>
                            </Eap>
                        </Config>
                    </EapHostConfig>
                </Configuration>
            </Eap>
        </Authentication>
    </NativeProfile>

    <Route>
        <Address>10.10.10.0</Address>
        <PrefixSize>24</PrefixSize>
    </Route>
</VPNProfile>
'@

# Configure the WMI Bridge for the signed-in user
$Options = New-Object Microsoft.Management.Infrastructure.Options.CimOperationOptions

$Options.SetCustomOption(
    'PolicyPlatformContext_PrincipalContext_Type',
    'PolicyPlatform_UserContext',
    $false
)

$Options.SetCustomOption(
    'PolicyPlatformContext_PrincipalContext_Id',
    $UserSid,
    $false
)

$Session = New-CimSession

try {
    # Prevent duplicate VPN profiles
    $ExistingProfile = $Session.EnumerateInstances(
        $Namespace, $ClassName, $Options
    ) | Where-Object InstanceID -eq $ProfileId

    if ($ExistingProfile) {
        return
    }

    # Create the VPN profile
    $Instance = New-Object Microsoft.Management.Infrastructure.CimInstance(
        $ClassName, $Namespace
    )

    $Instance.CimInstanceProperties.Add(
        [Microsoft.Management.Infrastructure.CimProperty]::Create(
            'ParentID', './Vendor/MSFT/VPNv2', 'String', 'Key'
        )
    )

    $Instance.CimInstanceProperties.Add(
        [Microsoft.Management.Infrastructure.CimProperty]::Create(
            'InstanceID', $ProfileId, 'String', 'Key'
        )
    )

    $Instance.CimInstanceProperties.Add(
        [Microsoft.Management.Infrastructure.CimProperty]::Create(
            'ProfileXML',
            [System.Security.SecurityElement]::Escape($ProfileXML),
            'String',
            'Property'
        )
    )

    $Session.CreateInstance(
        $Namespace, $Instance, $Options
    ) | Out-Null
}
finally {
    Remove-CimSession $Session
}
```

2. Navigate to **File** → **Save As...** (`Ctrl + Shift + S`).
3. Configure the following:

| Setting       | Value                  |
| ------------- | ---------------------- |
| File name     | Deploy-AlwaysOnVPN.ps1 |
| Save as type: | All Files (_._)        |
| Encoding:     | UTF-8                  |
4. In the address bar, enter `\\DC01\NETLOGON` and press **Enter**.

> [!important]
> The `TrustedRootCA` value corresponds to the existing `CORP-Root-CA` certificate thumbprint.
>
> Replace this value if the Certification Authority certificate has changed.

> [!note]
>-  `vpn.corp.test` identifies the external VPN endpoint, whereas `vpn01.corp.test` identifies the NPS server certificate used during EAP-TLS authentication.
>- NETLOGON provides a centralized location for domain scripts without requiring an additional SMB share or server.


---
## 2. Create the Always On VPN GPO

1. On `DC01`, open **Server Manager** → **Tools** → **Group Policy Management**.
2. Navigate to **Forest: corp.test** → **Domains** → **corp.test** → **Corp** → **Computers**.
3. Right-click `Laptops` → **Create a GPO in this domain, and Link it here...**.
4. Enter:

```text
Always On VPN Deployment
```

5. Click **OK**.
6. Right-click `Always On VPN Deployment` → **Edit**.
7. Navigate to **Computer Configuration** → **Preferences** → **Control Panel Settings** → **Scheduled Tasks**.
8. Right-click **Scheduled Tasks** → **New** → **Scheduled Task (At least Windows 7)**.
9. Configure:

| Setting | Value |
| --- | --- |
| Action | Update |
| Name | `Deploy Always On VPN` |
| User account | `NT AUTHORITY\SYSTEM` |
| Run whether user is logged on or not | Enabled |
| Run with highest privileges | Enabled |
10. Navigate to **Triggers** → **New...**.
11. Configure:

| Setting | Value |
| --- | --- |
| Begin the task | At log on |
| User | Any user |
| Delay task for | 30 seconds |
| Enabled | Yes |
12. Click **OK**.
13. Navigate to **Actions** → **New...**.
14. Under **Action**, select **Start a program**.
15. Under **Program/script**, enter:

```text
%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe
```

16. Under **Add arguments (optional)**, enter:

```text
-NoProfile -NonInteractive -ExecutionPolicy Bypass -File "\\corp.test\NETLOGON\Deploy-AlwaysOnVPN.ps1"
```

17. Click **OK**.
18. Navigate to **Conditions** and uncheck:

- Start the task only if the computer is on AC power.
- Stop if the computer switches to battery power.
- Navigate to **Settings** and Configure:

| Setting                                                         | Value                       |
| --------------------------------------------------------------- | --------------------------- |
| Allow task to be run on demand                                  | Enabled                     |
| If the task is already running, then the following rule applies | Do not start a new instance |

19. Click **Apply** → **OK**.
20. Close the Group Policy Management Editor.

> [!note]
> The GPO applies to computers in the `Laptops` OU.
>
> The scheduled task runs as SYSTEM, but the script creates the VPN profile in the signed-in user's context only if the user is a direct member of `GG_VPN_Users`.
>
> End users do not require administrative privileges.

---
## 3. Apply the Group Policy

1. Ensure that `WIN11-02` remains connected to the `vnet-corp` virtual network.
2. Sign in using an administrative account.
3. Open PowerShell as administrator and run:

```powershell
gpupdate /force
```

4. Sign out and Sign in as: `CORP\jsmith`.
5. Wait approximately 30 seconds for the scheduled task to execute.

> [!note]
> Corporate laptops receive their VPN configuration while connected to the corporate network before being assigned to employees for remote work.
>
> Once installed, the VPN profile operates independently of the deployment script.

---
## 5. Verification

### Verify Automatic VPN Profile Deployment

1. On `WIN11-02`, while signed in as `CORP\jsmith`, press `Win + I`.
2. Navigate to **Network & internet** → **VPN**.
3. Verify that the following VPN connection is present:

```text
Corporate VPN
```

4. Expand the VPN connection.
5. Verify that **Connect automatically** option is enabled.
<img width="1277" height="719" alt="Screenshot_20261225_185618" src="https://github.com/user-attachments/assets/8415b5e9-6430-47fb-89c7-e4f8bea55e4b" />

> [!note]
> The VPN should remain disconnected while the laptop is connected to the corporate network if Trusted Network Detection recognizes the `corp.test` network.
>
> Do not manually connect the VPN during this verification.

### Verify Deployment Restrictions

1. Sign out from `WIN11-02` and Sign in as `CORP\edavis`.
2. Wait approximately 30 seconds.
3. Navigate to **Settings** → **Network & internet** → **VPN**.
4. Verify that `Corporate VPN` is not present.
<img width="1276" height="721" alt="Screenshot_20261225_190244" src="https://github.com/user-attachments/assets/068ada67-7596-4902-af2b-4d0e26a82958" />

Expected behavior:

| User | VPN profile deployed |
| --- | --- |
| `jsmith` | Yes |
| `edavis` | No |


