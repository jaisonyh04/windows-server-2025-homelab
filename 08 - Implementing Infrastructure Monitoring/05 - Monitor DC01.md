### Purpose
Register `DC01` in Zabbix Server and configure infrastructure monitoring using the built-in Windows monitoring template to collect operating system metrics, monitor resource utilization, and detect availability issues.

---
## 1 - Access Zabbix Web Interface

1. Open a web browser on the Arch Linux host.
2. Navigate to: `http://10.10.10.20/zabbix`.
3. Sign in using the Zabbix administrator account.

---
## 2 - Create the Host

1. Navigate to **Data collection** → **Hosts** → **Create host**.
2. Configure the following parameters:

| Setting      | Value                                 |
| ------------ | ------------------------------------- |
| Host name    | `DC01`                                |
| Visible name | `DC01`                                |
| Templates    | `Windows by Zabbix agent`             |
| Host groups  | `Virtual Machines`                    |
| Description  | Windows Server 2025 Domain Controller |
| Monitored by | Server                                |
| Enabled      | Checked                               |

4. Under **Interfaces**, click **Add** → **Agent**.
5. Configure the agent interface:

|Setting|Value|
|---|---|
|Type|Agent|
|IP address|`10.10.10.10`|
|DNS name|`dc01.corp.test`|
|Connect to|IP|
|Port|`10050`|

6. Leave the remaining settings at their defaults.
7. Click **Add**.

> [!important]
> The `Windows by Zabbix agent` template provides predefined monitoring items, triggers, and discovery rules for Windows operating systems.

---
## 3 - Verify Host Availability

1. Navigate to **Monitoring** → **Hosts**.
2. Locate `DC01`.
3. Wait a few minutes for Zabbix to begin collecting data.
4. Verify that the **ZBX** availability indicator becomes green.

---
## 4 - Verify Collected Metrics

1. Navigate to **Monitoring** → **Latest data**.
2. Click **Reset** to reset previous filters.
3. Under **Hosts**, click **Select**.
4. In **Host groups** select `Virtual Machines`.
5. Select `DC01`.
6. Click **Apply**.
7. Verify that monitoring items display recent timestamps and values.

Expected monitoring metrics include:

|Category|Metrics|
|---|---|
|CPU|Utilization, processor queue|
|Memory|Total, available and utilization|
|Storage|Disk space, filesystem utilization|
|Network|Incoming and outgoing traffic|
|System|Hostname, operating system, uptime|
|Services|Windows service states|
|Agent|Availability and version|

>Some metrics depend on automatic discovery and may take longer to appear.

---
## 5 - Verify Graphs

1. Navigate to **Monitoring** → **Latest data**.
2. Click **Reset** to reset previous filters.
3. Under **Hosts**, click **Select**.
4. In **Host groups** select `Virtual Machines`.
5. Select `DC01`.
6. Click **Apply**.
7. Locate **CPU utilization**.
8. Click **Graph**.
9. Repeat for *memory* and *filesystem* utilization.
10. Verify that historical monitoring data is being recorded.

---
## 6 - Verify the Global Dashboard

1. Navigate to **Dashboards** → **Global view**.
2. Locate the **System information** widget.
3. Verify that two hosts are enabled.
4. Locate the **Host availability** widget.
5. Verify that both hosts are available.

---
## 7 - Test Host Availability Monitoring

1. On `DC01`, open `services.msc`.
2. Locate `Zabbix Agent`.
3. Right-click the service and select **Stop**.
4. From the Zabbix web interface, navigate to **Monitoring** → **Hosts**.
5. Wait until the agent availability indicator becomes red.
6. Navigate to **Monitoring** → **Problems**.
7. Wait for the agent availability problem to appear, according to the configured trigger timeout (5 min).
8. Return to `DC01` and start the `Zabbix Agent` service.
9. Verify that the availability indicator returns to green and the problem is resolved.

<img width="1202" height="280" alt="Screenshot_20261204_205724" src="https://github.com/user-attachments/assets/cddeda6a-99e3-41e5-9de0-50c9001a60c4" />
<img width="1265" height="134" alt="Screenshot_20261204_213052" src="https://github.com/user-attachments/assets/43251d9d-4b80-4299-ae62-704f52ef2d0b" />

