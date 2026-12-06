### Purpose
Configure Zabbix to monitor Windows Server Backup on `DC01`, detect backup disk unavailability, and collect backup success and failure events from Windows Event Logs.

---
## 1 - Configure Backup Event Monitoring

### Create the Backup Events Item

1. Navigate to **Data collection** → **Hosts**.
2. Click **Reset** to reset previous filters.
3. Click the ellipsis (**...**) next to `DC01`.
4. Under **Configuration**, select **Items** → **Create item**.
5. Configure the following parameters:

| Setting             | Value                                                  |
| ------------------- | ------------------------------------------------------ |
| Name                | Windows Server Backup - Events                         |
| Type                | Zabbix agent (active)                                  |
| Key                 | `eventlog[Microsoft-Windows-Backup,,,,^(4\|5)$,,skip]` |
| Type of information | Log                                                    |
| Update interval     | `1m`                                                   |
| History             | `30d`                                                  |
| Enabled             | Checked                                                |
6. Click **Add**.

### Item key explanation

|Parameter|Purpose|
|---|---|
|`Microsoft-Windows-Backup`|Windows Event Log channel|
|`^(4\\|5)$`|Matches event IDs 4 and 5|
|`skip`|Ignores existing historical events when monitoring begins|

---
## 2 - Configure Backup Failure Trigger

1. Navigate to **Data collection** → **Hosts**.
2. Click **Reset** to reset previous filters.
3. Click the ellipsis (**...**) next to `DC01`.
4. Under **Configuration**, select **Triggers** → **Create trigger**.
5. Configure the following parameters:

| Setting                       | Value                                                                             |
| ----------------------------- | --------------------------------------------------------------------------------- |
| Name                          | DC01: Windows Server Backup failed                                                |
| Severity                      | High                                                                              |
| Expression                    | `logeventid(/DC01/eventlog[Microsoft-Windows-Backup,,,,^(4\|5)$,,skip],,"^5$")=1` |
| OK event generation           | Expression                                                                        |
| PROBLEM event generation mode | Single                                                                            |
| Allow manual close            | Enabled                                                                           |
| Enabled                       | Checked                                                                           |
6. Click **Add**.

> [!NOTE]
> The `logeventid()` function evaluates the event ID of the most recently collected log entry.

---
## 3 - Configure Backup Disk Availability Monitoring

### Verify the Backup Disk GUID

On `DC01`, open PowerShell as Administrator.

```
Get-Disk | Select-Object Number,FriendlyName,Guid,HealthStatus,OperationalStatus
```

Verify the WMI query:

```
Get-CimInstance -Namespace root/Microsoft/Windows/Storage `
    -ClassName MSFT_Disk `
    -Filter "Guid='{<DISK_GUID>}' AND IsOffline=FALSE"
```

> [!important]
> Replace `<DISK_GUID>` with the actual backup disk serial number.
> Verify that the dedicated backup disk is returned.


> [!NOTE]
> The `MSFT_Disk` WMI class provides access to GPT disk identifiers and disk availability information.

### **Create the Backup Disk Item**

1. Navigate to **Data collection** → **Hosts**.
2. Click **Reset** to reset previous filters.
3. Click the ellipsis (**...**) next to `DC01`.
4. Under **Configuration**, select **Items** → **Create item**.
5. Configure the following parameters:

| Setting             | Value                                                                                                                    |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Name                | Windows Server Backup - Disk availability                                                                                |
| Type                | Zabbix agent                                                                                                             |
| Key                 | `wmi.getall[root\Microsoft\Windows\Storage,"SELECT Guid FROM MSFT_Disk WHERE Guid='{<DISK_GUID>}' AND IsOffline=FALSE"]` |
| Type of information | Numeric (unsigned)                                                                                                       |
| Update interval     | `1m`                                                                                                                     |
| Enabled             | Checked                                                                                                                  |

> [!important]
> Replace `<DISK_GUID>` with the actual backup disk serial number.

6. Navigate to the **Preprocessing** tab → **Add**.
7. Select **JavaScript**.
8. Enter:

```
return JSON.parse(value).length > 0 ? 1 : 0;
```

9. Click **Apply**.
10. Click **Test** → **Get value and test**, to verify the item and preprocessing.
11. Expected value: `1`.
12. Click **Add**.

> [!NOTE]
> The `wmi.getall` item key returns WMI query results as a JSON array.

|Value|Meaning|
|---|---|
|`1`|Backup disk detected and online|
|`0`|Backup disk missing or offline|

---
## 4 - Configure Backup Disk Failure Trigger

1. Navigate to **Data collection** → **Hosts**.
2. Click the ellipsis (**...**) next to `DC01`.
3. Under **Configuration**, select **Triggers** → **Create trigger**.
4. Configure the following parameters:

| Setting    | Value                                                                                                                                    |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Name       | `DC01: Backup disk unavailable`                                                                                                          |
| Severity   | **High**                                                                                                                                 |
| Expression | `max(/DC01/wmi.getall[root\Microsoft\Windows\Storage,"SELECT Guid FROM MSFT_Disk WHERE Guid='{<DISK_GUID>}' AND IsOffline=FALSE"],#3)=0` |
| Enabled    | Checked                                                                                                                                  |

> [!important]
> Replace `<DISK_GUID>` with the actual backup disk serial number.

5. Click **Add**.

### Verify Backup Disk Monitoring

1. Navigate to **Monitoring** → **Latest data**.
2. Click **Reset** to reset previous filters.
3. Under **Hosts**, select `DC01`.
4. Under **Name**, enter `Windows Server Backup`.
5. Click **Apply**.
6. Verify that **Windows Server Backup - Disk availability** returns `1`.

---
## 5 - Verify Backup Event Collection

On `DC01`:

1. Open **Server Manager** → **Tools** → **Windows Server Backup**.
2. Select **Local Backup**.
3. Under **Actions**, click **Backup Once** → **Scheduled backup options**.
4. Click **Next** → **Backup**.
5. Wait until the backup completes successfully.

On Zabbix:

1. Navigate to **Monitoring** → **Latest data**.
2. Click **Reset** to reset previous filters.
3. Under **Hosts**, select `DC01`.
4. Under **Name**, enter `Windows Server Backup`.
5. Click **Apply**.
6. Click **History** next to `Windows Server Backup - Events`.
7. Verify that the successful backup event has been collected.
8. **Expected result:** Event ID `4` indicating a successful backup.

> [!NOTE]
> The configured `skip` parameter ignores historical events. 
> The empty **Last value** is therefore expected until a new matching event is collected.

<img width="1278" height="719" alt="Screenshot_20261206_150251" src="https://github.com/user-attachments/assets/431268f8-e83d-41be-b4d9-63e63c1e5945" />
<img width="1734" height="567" alt="Screenshot_20261206_150152" src="https://github.com/user-attachments/assets/7ae3e811-4b85-4110-9ed5-80707cf12bcf" />
<img width="1735" height="423" alt="Screenshot_20261206_150405" src="https://github.com/user-attachments/assets/b4be9e1d-57d6-4830-87ac-812f72e17b09" />
