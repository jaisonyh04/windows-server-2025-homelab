### Purpose
Install and configure Zabbix Agent 2 on `DC01` to allow Zabbix Server to collect Windows Server performance metrics, service availability, and system information.

---
## **1 - Download Zabbix Agent 2**

1. Log in to `DC01` using an administrative account.
2. Open the [official Zabbix Agent download page](https://www.zabbix.com/download_agents/?utm_source=chatgpt.com).
3. Select the following options:

|Setting|Value|
|---|---|
|OS Distribution|Windows|
|OS Version|Server 2016 +|
|Hardware|amd64|
|Zabbix version|8.0 LTS|
|Encryption|OpenSSL|
|Packaging|MSI|

4. Download **Zabbix Agent 2 v8.0.0**.

---
## 2 - Install Zabbix Agent 2

1. Run the downloaded MSI installer.
2. Click **Next**.
3. Accept the End-User License Agreement.
4. Keep the default installation location.
5. Click **Next**.
6. Configure the agent using the following settings:

|Setting|Value|
|---|---|
|Host name|`DC01`|
|Zabbix server IP/DNS|`10.10.10.20`|
|Agent listen port|`10050`|
|Server or Proxy for active checks|`10.10.10.20:10051`|
|Enable PSK|Disabled|
|Add agent location to the PATH|Enabled|

7. Click **Next** → **Install** → **Finish**.

> [!important]
> The configured host name (`DC01`) must match the host name registered in the Zabbix web interface for active checks to work.

---
## 3 - Verify the Agent Configuration

1. Navigate to:

```
C:\Program Files\Zabbix Agent
```

2. Open `zabbix_agentd.conf` using Notepad.
3. Verify the following parameters:

```
Server=10.10.10.20
ServerActive=10.10.10.20:10051
Hostname=DC01
ListenPort=10050
```

|Parameter|Purpose|
|---|---|
|`Server`|Authorized server for passive checks|
|`ServerActive`|Server from which the agent obtains active checks|
|`Hostname`|Host identification for active checks|
|`ListenPort`|Port used for incoming passive checks|

---
## 4 - Verify the Windows Service

1. Open **Run** (`Win + R`) → `services.msc`.
2. Locate **Zabbix Agent**.
3. Verify the following:

|Setting|Expected value|
|---|---|
|Service status|Running|
|Startup type|Automatic (Delayed Start)|

Alternatively, verify using PowerShell:

```
Get-Service -DisplayName "Zabbix Agent 2"
```

---
## 5 - Verify Windows Firewall Configuration

1. Open **Run** (`Win + R`) → `wf.msc` → **Inbound Rules**.
2. Locate the firewall rule created by the Zabbix installer.
3. Verify that the rule permits incoming TCP connections on port `10050`.
4. Open the rule's **Properties**.
5. Under **Scope** → **Remote IP address**, restrict access to `10.10.10.20`.
6. Under **Advanced** → **Profiles**, enable the **Domain** profile.
7. Click **Apply** → **OK**.

If the installer did not create a firewall rule, create an inbound port rule with these settings.

| Setting           | Value                    |
| ----------------- | ------------------------ |
| Name              | Zabbix Agent - TCP 10050 |
| Direction         | Inbound                  |
| Protocol          | TCP                      |
| Local port        | `10050`                  |
| Remote IP address | `10.10.10.20`            |
| Action            | Allow                    |
| Profile           | Domain                   |

---
## 6 - Verify Network Connectivity

### 6.1 - Verify active check connectivity

On `DC01`, open PowerShell:

```
Test-NetConnection 10.10.10.20 -Port 10051
```

Expected result:

```
TcpTestSucceeded : True
```

### 6.2 - Verify passive check connectivity

On `zabbix01`, install the Zabbix testing utility:

```
sudo apt install zabbix-get
```

Query the Windows agent:

```
zabbix_get -s 10.10.10.10 -k agent.ping
```

Expected output:

```
1
```

Verify the agent version:

```
zabbix_get -s 10.10.10.10 -k agent.version
```

Expected output:

```
8.0.0
```


