### Purpose
Complete the Zabbix frontend configuration, establish connectivity with the PostgreSQL database, and verify access to the monitoring dashboard.

---
## 1 - Configure Apache and PHP-FPM Integration

### 1.1 - Verify PHP Installation

1. Verify the installed PHP version:

```bash
php -v
```

2. Identify the PHP-FPM service:

```bash
systemctl list-unit-files 'php*-fpm.service'
```

### 1.2 - Enable Apache Modules

1. Enable the required Apache modules:

```bash
sudo a2enmod proxy proxy_fcgi setenvif
```

2. Enable the PHP-FPM configuration:

```bash
sudo a2enconf php8.5-fpm
```

> The `proxy_fcgi` module allows Apache to forward PHP requests to PHP-FPM instead of serving raw PHP source code.

### 1.3 - Start and Enable PHP-FPM

```bash
sudo systemctl enable --now php8.5-fpm
```

### 1.4 - Validate Apache Configuration

1. Check the Apache configuration syntax:

```bash
sudo apache2ctl configtest
```

2. Expected output: `Syntax OK`.
3. Restart Apache:

```bash
sudo systemctl restart apache2
```

### 1.5 - Verify Services and Modules

1. Verify that Apache and PHP-FPM are running:

```bash
systemctl is-active apache2 php8.5-fpm
```

2. Verify the enabled Apache proxy modules:

```bash
sudo apache2ctl -M | grep -E 'proxy|fcgi'
```

3. Expected modules:

```text
proxy_module (shared)
proxy_fcgi_module (shared)
```

---
## 2 - Access the Web Interface

1. Open a web browser on the Arch Linux host.
2. Navigate to: `http://10.10.10.20/zabbix`.
3. Default language: **English (en****_****US)**.
4. Click **Next step**.

---
## 3 - Check of Pre-requisites

1. Verify that all mandatory requirements display **OK**.
2. Resolve any failed mandatory requirements before continuing.
3. Click **Next step**.

> This step verifies that the PHP environment meets the Zabbix frontend requirements. Optional warnings do not necessarily prevent installation.

---
## 4 - Configure DB Connection

1. Database type: `PostgreSQL`.
2. Database host: `localhost`.
3. Database port: `5432`.
4. Database name: `zabbix`.
5. Database schema: Leave empty (if displayed).
6. Store credentials in: **Plain text**.
7. User: `zabbix`.
8. Password: `<DB_PASSWORD>`.
9. Database TLS encryption: **Disabled**.
10. Click **Next step**.

> [!important]
> Use the PostgreSQL password created during [[02 - Install and Configure Zabbix Server]]. 
> The frontend and Zabbix Server must connect to the same database.


---
## 5 - Settings

1. Zabbix server name: `zabbix01`.
2. Default time zone: `<REGION>/<COUNTRY>`.
3. Default theme: **Dark**.
4. Encrypt connections from Web interface: **Disabled**.
5. Click **Next step**.

>The server name is a display label used within the web interface. It does not modify the Ubuntu hostname.

---
## 6 - Pre-installation Summary

1. Review the configuration.
2. Verify the database connection parameters.
3. Click **Next step**.

## 7 - Install

1. Wait until the frontend configuration completes.
2. Verify that the installation reports success.
3. Click **Finish**.

>The installation wizard generates the `zabbix.conf.php` frontend configuration file.

---
## 8 - Sign In

1. Username: `Admin`.
2. Password: `zabbix`.
3. Click **Sign in**.

> The default `Admin` account has Zabbix Super Admin privileges. It is independent of Ubuntu and Active Directory accounts.

## 9 - Change the Default Administrator Password

1. Navigate to **User settings** → **Profile**.
2. Select **Change password**.
3. Enter the current password if requested.
4. New password: `<ZABBIX_ADMIN_PASSWORD>`.
5. Confirm the new password.
6. Click **Update**.

> [!important]
> Changing the default administrator password immediately after installation is recommended by Zabbix.

---
## 10 - Verify the Installation

1. Sign out and sign in using the new administrator password.
2. Navigate to **Reports** → **System information**.
3. Verify the following:

|Parameter|Expected result|
|---|---|
|Zabbix server is running|Yes|
|Zabbix server version|8.0.x|
|Zabbix frontend version|8.0.x|

4. Navigate to **Monitoring** → **Hosts**.
5. Verify that the default `Zabbix server` host is present.
6. Navigate to **Monitoring** → **Latest data**.
7. Select the `Zabbix server` host.
8. Verify that monitoring metrics are being collected.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a3f8a7af-6a02-4e29-ac19-32ff45ce7bb2" />

