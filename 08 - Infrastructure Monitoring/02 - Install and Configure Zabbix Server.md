### Purpose
Install and configure *Zabbix Server* on `zabbix01` to provide centralized infrastructure monitoring for `DC01`.

Software stack:

|Component|Technology|
|---|---|
|Operating system|Ubuntu Server 26.04.1 LTS|
|Monitoring platform|Zabbix|
|Database server|PostgreSQL|
|Web server|Apache|
|Web frontend|PHP|
|Monitoring agent|Zabbix Agent 2|
|Server IP address|`10.10.10.20`|


> [!NOTE]
> - **PostgreSQL** will store monitoring data, configuration, events, and historical metrics. 
> - **Apache** will serve the Zabbix web interface, accessible from the Arch Linux host.

---
## 1 - Install the Zabbix Repository

1. Download the official repository package:

```
wget https://repo.zabbix.com/zabbix/8.0/release/ubuntu/pool/main/z/zabbix-release/zabbix-release_8.0-1+ubuntu26.04_all.deb
```

2. Install the repository package:

```
sudo dpkg -i zabbix-release_8.0-1+ubuntu26.04_all.deb
```

3. Update the APT package index:

```
sudo apt update
```

4. Verify the available Zabbix version and repository:

```
apt-cache policy zabbix-server-pgsql
```

>The candidate version should belong to the `8.0` series and originate from `repo.zabbix.com`.

> [!NOTE]
> The `zabbix-release` package configures the official Zabbix APT repository. It does not install Zabbix Server itself.

---
## 2 - Install Zabbix and PostgreSQL

1. Install PostgreSQL:

```
sudo apt install postgresql
```

2. Install the Zabbix components:

```
sudo apt install zabbix-server-pgsql zabbix-frontend-php php-pgsql zabbix-apache-conf zabbix-sql-scripts zabbix-agent2
```

### Package overview

|Package|Purpose|
|---|---|
|`postgresql`|Database server|
|`zabbix-server-pgsql`|Zabbix Server with PostgreSQL support|
|`zabbix-frontend-php`|Web management interface|
|`php-pgsql`|PHP connectivity to PostgreSQL|
|`zabbix-apache-conf`|Apache configuration for Zabbix|
|`zabbix-sql-scripts`|Initial database schema and data|
|`zabbix-agent2`|Local monitoring of ZABBIX01|

3. Verify PostgreSQL:

```
sudo systemctl status postgresql
pg_lsclusters
```

>The PostgreSQL cluster should report `online`.

---
## 3 - Create the Zabbix Database

1. Create the PostgreSQL user:

```
sudo -u postgres createuser --pwprompt zabbix
```

2. Enter and confirm a dedicated database password.
3. Create the database:

```
sudo -u postgres createdb -O zabbix zabbix
```

|Setting|Value|
|---|---|
|Database name|`zabbix`|
|Database owner|`zabbix`|
|Database password|`<DB_PASSWORD>`|
|Database host|`localhost`|
|Database port|`5432`|

4. Verify database authentication:

```
psql -h localhost -U zabbix -d zabbix
```

5. Exit the PostgreSQL interactive shell:

```
\q
```

> The PostgreSQL user `zabbix` is a database role, separate from the Linux system account named `zabbix`.

---
## 4 - Import the Initial Database Schema

1. Import the Zabbix database schema and initial data:

```
zcat /usr/share/zabbix/sql-scripts/postgresql/server.sql.gz | psql -h localhost -U zabbix -d zabbix -v ON_ERROR_STOP=1
```

2. Enter the database password when prompted.
3. Wait until the import completes.
4. Verify that the database tables were created:

```
psql -h localhost -U zabbix -d zabbix -c '\dt'
```

>The output should display multiple Zabbix database tables.

---
## 5 - Configure Zabbix Server

1. Open the Zabbix Server configuration file:

```
sudo nano /etc/zabbix/zabbix_server.conf
```

2. Locate and configure the following parameters:

```
DBHost=localhost
DBName=zabbix
DBUser=zabbix
DBPassword=<DB_PASSWORD>
```

3. Save and close the file:

- `Ctrl + O` — Save.
- `Enter` — Confirm.
- `Ctrl + X` — Exit.

---
## 6 - Start and Enable Services

1. Start or restart the required services:

```
sudo systemctl restart zabbix-server zabbix-agent2 apache2
```

2. Enable the services to start automatically at boot:

```
sudo systemctl enable postgresql zabbix-server zabbix-agent2 apache2
```

---
## 7 - Verify the Installation

### 7.1 - Verify service status

```
systemctl is-active postgresql zabbix-server zabbix-agent2 apache2
```

Expected output:

```
active
active
active
active
```

### 7.2 - Verify listening ports

```
sudo ss -lntp
```

Expected listening ports:

|Port|Service|
|---|---|
|TCP 80|Apache|
|TCP 5432|PostgreSQL (localhost)|
|TCP 10050|Zabbix Agent 2|
|TCP 10051|Zabbix Server|

### 7.3 - Verify Zabbix Server logs

```
sudo tail -n 30 /var/log/zabbix/zabbix_server.log
```

> [!NOTE]
> Verify that Zabbix Server starts successfully without database connection errors.

 