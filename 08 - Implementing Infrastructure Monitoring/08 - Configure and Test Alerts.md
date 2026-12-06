### Purpose
Configure Zabbix to send email notifications when monitoring problems are detected and recovery notifications when those problems are resolved.

This procedure will use `DC01` to simulate a monitoring problem without interrupting critical Active Directory services.

---
## 1 - Verify Service Failure Triggers

1. Navigate to **Data collection** → **Hosts**.
2. Click **Reset** to reset previous filters.
3. Click the ellipsis (**...**) next to `DC01` → Click **Triggers**.
4. Search for **NTDS**.
5. Verify that the corresponding service failure trigger exists and is enabled.
6. Repeat for **DNS**, **Netlogon**, **KDC**, **DFSR**, **ADWS**, **Windows Server Backup failed** and **Backup disk unavailable**.

---
## 2 - Configure Email Media Type

1. Navigate to **Alerts** → **Media types** → **Create media type**.
2. Configure the SMTP settings.

| Setting        | Value                   |
| -------------- | ----------------------- |
| Name           | `Email`                 |
| Type           | `Email`                 |
| Email provider | `Gmail`                 |
| Email          | `<Your_Gmail_address>`  |
| Authentication | `Username and password` |
| Password       | `<Google_App_Password>` |
| Message format | `HTML`                  |
| Enabled        | `Checked`               |

3. Navigate to the **Message templates** tab.
4. Verify that **Problem** and **Problem recovery** templates exist. Add them if missing.
5. Click **Update**.

> [!NOTE]
> - Gmail requires an eligible account with two-step verification enabled to generate an App Password. 
> - Do not use your regular Google account password.
> - Zabbix also supports other SMTP providers and OAuth authentication.

---
## 3 - Test Email Delivery

1. Navigate to **Alerts** → **Media types**.
2. Locate `Email`.
3. Under **Actions**, click **Test**.
4. Configure the following parameters:

| Setting | Value                                    |
| ------- | ---------------------------------------- |
| Send to | `<Your_email_address>`                   |
| Subject | `Zabbix - Test notification`             |
| Message | `Email notification test from zabbix01.` |

5. Click **Test**.
6. Verify that Zabbix reports successful delivery.
7. Verify that the email arrives in your inbox.

---
## 4 - Configure User Media

1. Navigate to **Users** → **Users**.
2. Select `Admin`.
3. Navigate to the **Media** tab.
4. Click **Add**.
5. Configure the following parameters:

| Setting         | Value                  |
| --------------- | ---------------------- |
| Type            | **Email**              |
| Send to         | `<Your_email_address>` |
| When active     | `1-7,00:00-24:00`      |
| Use if severity | All severities         |
| Enabled         | Checked                |

6. Click **Add**.
7. Click **Update**.

> [!NOTE]
> User media defines the notification destination for a specific Zabbix user.

---
## 5 - Configure Trigger Action

1. Navigate to **Alerts** → **Actions** → **Trigger actions**.
2. Click **Create action**.
3. Configure the following parameters:

| Setting | Value                           |
| ------- | ------------------------------- |
| Name    | `Homelab - Email notifications` |
| Enabled | `Checked`                       |

4. Under **Conditions**, click **Add**.
5. Configure the following condition:

|Setting|Value|
|---|---|
|Type|**Trigger severity**|
|Operator|**is greater than or equals**|
|Severity|**Warning**|

6. Click **Add**.

### Configure Problem Notifications

1. Navigate to the **Operations** tab.
2. Under **Operations**, click **Add**.
3. Configure the following parameters:

|Setting|Value|
|---|---|
|Operation type|**Send message**|
|Steps|`1 - 1`|
|Send to users|`Admin`|
|Send to media type|**Email**|
|Custom message|Unchecked|

4. Click **Add**.

### Configure Recovery Notifications

1. Under **Recovery operations**, click **Add**.
2. Configure the following parameters:

|Setting|Value|
|---|---|
|Operation type|**Notify all involved**|
|Custom message|Unchecked|

3. Click **Add**.
4. Click **Add** to save the trigger action.

> [!NOTE]
> Recovery operations notify recipients when an existing problem is resolved.

---

## 6 - Test Problem Notifications

On `DC01`, open PowerShell as Administrator.

1. Stop the Zabbix Agent 2 service:

```
Stop-Service -Name "Zabbix Agent 2"
```

2. Verify the service status:

```
Get-Service -Name "Zabbix Agent 2"
```

Expected status: `Stopped`.

3. On Zabbix, navigate to **Monitoring** → **Problems**.
4. Click **Reset**.
5. Under **Hosts**, select `DC01`.
6. Click **Apply**.
7. Wait until the agent availability trigger generates a problem.
8. Verify that a problem notification arrives by email.

> The detection time depends on the existing agent availability trigger configuration.

---
## 7 - Test Recovery Notifications

On `DC01`, start the Zabbix Agent 2 service:

```
Start-Service -Name "Zabbix Agent 2"
```

Verify the service status:

```
Get-Service -Name "Zabbix Agent 2"
```

Expected status: `Running`.

1. Navigate to **Monitoring** → **Problems**.
2. Verify that the agent availability problem is resolved.
3. Verify that a recovery notification arrives by email.

---
## 8 - Verify Notification History

1. Navigate to **Reports** → **Action log**.
2. Review the problem and recovery notifications.
3. Verify that both notifications have the status `Sent`.