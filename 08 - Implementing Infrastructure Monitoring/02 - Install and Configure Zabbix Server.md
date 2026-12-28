### Purpose
Install and configure *Zabbix Server* on `zabbix01` to provide centralized infrastructure monitoring for `DC01`.

> [!NOTE]
> - **PostgreSQL** will store monitoring data, configuration, events, and historical metrics. 
> - **Apache** will serve the Zabbix web interface, accessible from the Arch Linux host.

---
## 1. Install the Zabbix Repository

1. Download the official repository package:

```bash
wget https://repo.zabbix.com/zabbix/8.0/release/ubuntu/pool/main/z/zabbix-release/zabbix-release_8.0-1+ubuntu26.04_all.deb
```

2. Install the repository package:

```bash
sudo dpkg -i zabbix-release_8.0-1+ubuntu26.04_all.deb
```

3. Update the APT package index:

```bash
sudo apt update
```

4. Verify the available Zabbix version and repository:

```bash
apt-cache policy zabbix-server-pgsql
```

>The candidate version should belong to the `8.0` series and originate from `repo.zabbix.com`.

---
## 2. Install Zabbix and PostgreSQL

1. Install PostgreSQL:

```bash
sudo apt install postgresql
```

2. Install the Zabbix components:

```bash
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

```bash
sudo systemctl status postgresql
pg_lsclusters
```

>The PostgreSQL cluster should report `online`.

---
## 3. Create the Zabbix Database

1. Create the PostgreSQL user:

```bash
sudo -u postgres createuser --pwprompt zabbix
```

2. Enter and confirm a dedicated database password.
3. Create the database:

```bash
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

```bash
psql -h localhost -U zabbix -d zabbix
```

5. Exit the PostgreSQL interactive shell:

```bash
\q
```

> The PostgreSQL user `zabbix` is a database role, separate from the Linux system account named `zabbix`.

---
## 4. Import the Initial Database Schema

1. Import the Zabbix database schema and initial data:

```bash
zcat /usr/share/zabbix/sql-scripts/postgresql/server.sql.gz | psql -h localhost -U zabbix -d zabbix -v ON_ERROR_STOP=1
```

2. Enter the database password when prompted.
3. Wait until the import completes.
4. Verify that the database tables were created:

```bash
psql -h localhost -U zabbix -d zabbix -c '\dt'
```

>The output should display multiple Zabbix database tables.

---
## 5. Configure Zabbix Server

1. Open the Zabbix Server configuration file:

```bash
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
## 6. Start and Enable Services

1. Start or restart the required services:

```bash
sudo systemctl restart zabbix-server zabbix-agent2 apache2
```

2. Enable the services to start automatically at boot:

```bash
sudo systemctl enable postgresql zabbix-server zabbix-agent2 apache2
```

---
## 7. Verify the Installation

### Verify service status

```bash
systemctl is-active postgresql zabbix-server zabbix-agent2 apache2
```

Expected output:

```bash
active
active
active
active
```

### Verify listening ports

```bash
sudo ss -lnt
```

Expected listening ports:

|Port|Service|
|---|---|
|TCP 80|Apache|
|TCP 5432|PostgreSQL (localhost)|
|TCP 10050|Zabbix Agent 2|
|TCP 10051|Zabbix Server|

### Verify Zabbix Server logs

```bash
sudo tail -n 30 /var/log/zabbix/zabbix_server.log
```

> [!NOTE]
> Verify that Zabbix Server starts successfully without database connection errors.

 