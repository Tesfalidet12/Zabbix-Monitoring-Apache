# Zabbix 7.0 Server Monitoring & Alerting Lab

**Repository Description:** Hands-on infrastructure monitoring lab deploying Zabbix 7.0.33 with MySQL 8.4 and Apache2 on Ubuntu 26.04 LTS, configuring custom service and CPU triggers, and validating alerts through live Apache downtime and `stress` CPU load tests.

**GitHub Topics:** `zabbix` `monitoring` `linux` `ubuntu` `mysql` `apache2` `infrastructure-monitoring` `cybersecurity` `sysadmin` `homelab`

---

## Project Overview

This repository documents a hands-on deployment of **Zabbix 7.0** on an Ubuntu 26.04 LTS virtual machine (`linux-server`, `192.168.13.138`). Zabbix is an open-source monitoring platform used to track servers, network devices, applications, and services, collect performance metrics, and alert administrators when problems occur.

In this lab, I installed the Zabbix server, agent, and Apache/PHP web frontend, configured the MySQL 8.4 database backend, completed the web setup wizard, and tested two custom monitoring checks:
1. **Apache HTTP Service Availability** (`net.tcp.service[http,,80]`) with a `High` severity trigger, verified by stopping `apache2`.
2. **CPU Utilization Monitoring** (`system.cpu.util`), verified by generating 100% CPU load with the `stress` tool.

![Zabbix Monitoring Lab Architecture](diagrams/zabbix-monitoring-architecture.png)
*Overview of the Zabbix 7.0 monitoring stack, database backend, web frontend, and live tests performed in this lab.*

---

## Objectives

* Install Zabbix 7.0 server, agent, SQL scripts, and Apache/PHP frontend on Ubuntu 26.04 LTS.
* Create the `zabbix` MySQL database (`utf8mb4` / `utf8mb4_bin`), configure database privileges, and verify schema import (`dbversion` `7000000`).
* Complete the Zabbix web setup wizard (`http://192.168.13.138/zabbix/setup.php`).
* Create a custom item and `High` severity trigger to monitor Apache (`80/tcp`) and verify alerting during a controlled service outage.
* Configure a CPU utilization trigger and generate load using `stress` to observe live metrics on the Zabbix dashboard.

---

## Lab Environment

| Component | Details |
| :--- | :--- |
| **Operating System** | Ubuntu 26.04 LTS (`resolute`, `linux-server`) |
| **Server IP** | `192.168.13.138` |
| **Zabbix Version** | Zabbix `7.0.33` (`Tescrypt-Zabbix`) |
| **Database** | MySQL `8.4.13` (`127.0.0.1:3306`, database `zabbix`) |
| **Web Server / PHP** | Apache2 + PHP `8.5` |
| **Load Testing Tool** | `stress` `1.0.7-2` |

---

## Repository Structure

```text
zabbix-monitoring-lab/
├── README.md
├── LICENSE
├── .gitignore
├── diagrams/
│   └── zabbix-monitoring-architecture.png
└── screenshots/
    ├── 01-zabbix-packages-install.png
    ├── 02-mysql-create-zabbix-db.png
    ├── 03-mysql-create-user-and-privileges.png
    ├── 04-zabbix-server-conf-db-settings.png
    ├── 05-restart-zabbix-and-apache-services.png
    ├── 06-web-setup-welcome.png
    ├── 07-web-setup-db-connection.png
    ├── 08-mysql-bind-address-config.png
    ├── 09-schema-import-and-zabbix-status.png
    ├── 10-web-setup-server-settings.png
    ├── 11-web-setup-preinstall-summary.png
    ├── 12-web-setup-complete.png
    ├── 13-create-apache-status-item.png
    ├── 14-create-apache-down-trigger.png
    ├── 15-stop-and-start-apache2-test.png
    ├── 16-dashboard-apache-down-alert.png
    ├── 17-create-high-cpu-trigger.png
    ├── 18-install-stress-tool.png
    ├── 19-run-cpu-stress-test.png
    └── 20-dashboard-100-percent-cpu.png
```

---

## Setup & Installation

### 1. Install Zabbix 7.0 Packages
After adding the official Zabbix 7.0 repository package, I updated the package index and installed the Zabbix server, frontend, Apache configuration, SQL scripts, and agent:

```bash
sudo apt update
sudo apt install -y zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-agent
```

![Zabbix Package Installation](screenshots/01-zabbix-packages-install.png)
*Updating repositories and installing Zabbix 7.0 packages along with Apache2 and PHP 8.5 dependencies.*

### 2. Create the MySQL Database & User
Inside MySQL 8.4 (`sudo mysql -u root`), I created the `zabbix` database with `utf8mb4` encoding, created the `zabbix@localhost` user, granted privileges, and temporarily enabled `log_bin_trust_function_creators` for schema import:

```sql
CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;
SHOW DATABASES;
CREATE USER 'zabbix'@'localhost' IDENTIFIED BY '<strong-password>';
GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'localhost';
SET GLOBAL log_bin_trust_function_creators = 1;
QUIT;
```

![MySQL Create Database](screenshots/02-mysql-create-zabbix-db.png)
*Creating the `zabbix` database with `utf8mb4` character set and `utf8mb4_bin` collation.*

![MySQL Create User](screenshots/03-mysql-create-user-and-privileges.png)
*Creating the `zabbix` database user, granting privileges on `zabbix.*`, and enabling `log_bin_trust_function_creators` (password redacted).*

### 3. Configure `zabbix_server.conf` & Restart Services
I set `DBUser=zabbix` and `DBPassword` in `/etc/zabbix/zabbix_server.conf`, then restarted and checked `zabbix-server`, `zabbix-agent`, and `apache2`:

```bash
sudo nano /etc/zabbix/zabbix_server.conf
sudo systemctl restart zabbix-server zabbix-agent apache2
systemctl is-active zabbix-server zabbix-agent apache2
```

![Zabbix Server Config](screenshots/04-zabbix-server-conf-db-settings.png)
*Configuring `DBUser=zabbix` and `DBPassword` inside `/etc/zabbix/zabbix_server.conf` (password redacted).*

![Restart Services](screenshots/05-restart-zabbix-and-apache-services.png)
*Confirming `zabbix-server`, `zabbix-agent`, and `apache2` are all `active`.*

### 4. MySQL Bind Address, Schema Verification & Web Setup
I accessed the web installer at `http://192.168.13.138/zabbix/setup.php`, configured MySQL (`127.0.0.1`, database `zabbix`, TLS enabled), updated `/etc/mysql/mysql.conf.d/mysqld.cnf` (`bind-address = 0.0.0.0`), verified the imported schema version (`7000000`), reset `log_bin_trust_function_creators = 0`, and finished the frontend setup.

```bash
zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | sudo mysql --default-character-set=utf8mb4 -uzabbix -p -h 127.0.0.1 zabbix
sudo mysql -e "SELECT mandatory FROM zabbix.dbversion;"
sudo mysql -e "SET GLOBAL log_bin_trust_function_creators = 0;"
sudo systemctl restart zabbix-server
sudo systemctl status zabbix-server
```

![Web Setup Welcome](screenshots/06-web-setup-welcome.png)
*Opening the Zabbix 7.0 web setup wizard at `192.168.13.138/zabbix/setup.php`.*

![Web Setup DB Connection](screenshots/07-web-setup-db-connection.png)
*Configuring the MySQL connection (`127.0.0.1`, database `zabbix`, user `zabbix`, TLS encryption enabled).*

![MySQL Bind Address](screenshots/08-mysql-bind-address-config.png)
*Updating `bind-address` and `mysqlx-bind-address` to `0.0.0.0` in `/etc/mysql/mysql.conf.d/mysqld.cnf`.*

![Schema Check and Zabbix Status](screenshots/09-schema-import-and-zabbix-status.png)
*Confirming the schema was already imported (`dbversion = 7000000`), disabling `log_bin_trust_function_creators`, and verifying `zabbix-server.service` is running (password redacted).*

![Web Setup Settings](screenshots/10-web-setup-server-settings.png)
*Setting the Zabbix server name to `Tescrypt-Zabbix` with UTC time zone and Blue theme.*

![Pre-installation Summary](screenshots/11-web-setup-preinstall-summary.png)
*Reviewing the Zabbix pre-installation summary before writing the configuration file.*

![Web Setup Complete](screenshots/12-web-setup-complete.png)
*Zabbix frontend installation completed with `conf/zabbix.conf.php` created.*

---

## Monitoring Configuration & Testing

### Test 1: Apache HTTP Service Availability & Outage Alert
I created a Zabbix agent item (`Apache Service Status`) using key `net.tcp.service[http,,80]` polling every 1 minute on `127.0.0.1:10050`, then added a `High` severity trigger (`Apache Is DOWN on {HOST.NAME}`) with expression:

```text
last(/Zabbix server/net.tcp.service[http,,80])=0
```

To verify it worked, I stopped `apache2` briefly and then started it again:

```bash
sudo systemctl stop apache2
sudo systemctl status apache2
sudo systemctl start apache2
```

![Create Apache Item](screenshots/13-create-apache-status-item.png)
*Creating the `Apache Service Status` item using `net.tcp.service[http,,80]` with a 1-minute update interval.*

![Create Apache Trigger](screenshots/14-create-apache-down-trigger.png)
*Creating the `High` severity trigger `Apache Is DOWN on {HOST.NAME}` when the last check equals `0`.*

![Stop and Start Apache](screenshots/15-stop-and-start-apache2-test.png)
*Stopping `apache2` to simulate a web server outage, confirming `inactive (dead)` status, and restarting it.*

![Apache Down Alert on Dashboard](screenshots/16-dashboard-apache-down-alert.png)
*Zabbix Global View dashboard displaying the `High` severity problem `Apache Is DOWN on Zabbix server` with duration `1m 47s`.*

---

### Test 2: CPU Load Monitoring with `stress`
Next, I created a CPU trigger (`HIGH CPU usage on {HOST.NAME}`, severity `Average`) and installed the `stress` utility to saturate 4 CPU workers for 120 seconds:

```bash
sudo apt install stress -y
stress --cpu 4 --timeout 120
```

![Create CPU Trigger](screenshots/17-create-high-cpu-trigger.png)
*Creating the `HIGH CPU usage on {HOST.NAME}` trigger with `Average` severity.*

![Install Stress Tool](screenshots/18-install-stress-tool.png)
*Installing `stress` (`1.0.7-2`) on the Ubuntu server.*

![Run Stress Test](screenshots/19-run-cpu-stress-test.png)
*Running `stress --cpu 4 --timeout 120` to generate sustained CPU load.*

![Dashboard 100% CPU](screenshots/20-dashboard-100-percent-cpu.png)
*Zabbix Global View dashboard capturing `100.00%` CPU utilization (`1m avg: 3.25`, `5m avg: 1.26`) during the stress test.*

> **Observation on the CPU Trigger Expression:** During the stress test, the dashboard accurately recorded `100.00%` CPU utilization, but no `Average` problem alert fired because the trigger expression was saved as `last(/Zabbix server/system.cpu.util)=0` instead of a threshold like `last(/Zabbix server/system.cpu.util)>80`.

---

## Lab Analysis Questions

1. **What is the primary purpose of Zabbix in a network environment?**
   Zabbix monitors servers, network devices, applications, and services. It collects performance data and alerts administrators when problems occur.
2. **Which command is used to add the official Zabbix 7.0 repository on Ubuntu?**
   `wget` downloads the Zabbix repository package, `dpkg -i` installs it, and `apt update` refreshes the package list.
3. **Why must the Zabbix database use the `utf8mb4` character set?**
   It allows the database to store different languages, special characters, and symbols correctly without encoding errors.
4. **What is the purpose of setting `log_bin_trust_function_creators = 1` before importing the Zabbix schema?**
   It allows MySQL users to create stored functions and triggers without `SUPER` privileges when binary logging is enabled, preventing import errors.
5. **Why should you use `127.0.0.1` instead of `localhost` when configuring the database host in Zabbix?**
   `127.0.0.1` forces a TCP connection to the local database, while `localhost` typically uses a Unix socket. Using `127.0.0.1` helps avoid socket and permission mismatches.
6. **What does changing `bind-address` to `0.0.0.0` in the MySQL configuration file achieve?**
   It allows MySQL to listen on all IPv4 network interfaces, making remote connections possible if firewall rules and database user privileges allow them.
7. **Which three services must be restarted and enabled after completing the Zabbix installation?**
   `zabbix-server`, `zabbix-agent`, and `apache2` — running the monitoring server, local agent, and web interface.
8. **What are the default administrator username and password for the Zabbix web interface, and why should they be changed?**
   The default credentials are `Admin` / `zabbix`. They should be changed immediately to prevent unauthorized access.
9. **What error message in the Zabbix server log indicates that the database schema was not imported correctly?**
   Common messages include `Table 'zabbix.users' doesn't exist` and `cannot use database 'zabbix': database is not a Zabbix database`.
10. **Name three types of infrastructure components that Zabbix can monitor and give one example metric for each.**
    * **Servers:** CPU usage
    * **Network Devices:** Network traffic or packet loss
    * **Applications & Web Services:** Response time or availability

---

## What I Learned & Limitations

### What I Learned
* **End-to-End Stack Troubleshooting:** Deploying Zabbix required coordinating MySQL encoding (`utf8mb4_bin`), binary-logging privileges (`log_bin_trust_function_creators`), schema version checks (`zabbix.dbversion`), and systemd service states (`zabbix-server`, `zabbix-agent`, `apache2`).
* **Active Service Alerting:** Combining a lightweight TCP service check (`net.tcp.service[http,,80]`) with a trigger reliably detected Apache downtime and tracked outage duration on the dashboard.
* **Trigger Logic Precision:** Testing with `stress` showed the difference between collecting metrics (which worked and hit `100.00%`) and writing an accurate trigger condition (`>80` rather than `=0`).

### Limitations
* **Single-Host Scope:** Only the local Zabbix server (`127.0.0.1:10050`) was monitored; no remote Linux/Windows agents or SNMP network switches were added in this lab.
* **Dashboard Alerts Only:** External notification channels (email, Slack, Telegram, or webhook actions) were not configured.
* **Lab Network Security:** The Zabbix frontend was accessed over plain HTTP (`192.168.13.138/zabbix`) and MySQL was set to `bind-address = 0.0.0.0` for testing—both would be restricted with HTTPS and firewall rules in production.

---

## Summary

This lab demonstrated how to deploy Zabbix 7.0 on Ubuntu 26.04 LTS with MySQL 8.4 and Apache2, verify database schema setup, and configure custom monitoring items and triggers. Stopping `apache2` successfully generated a `High` severity alert on the dashboard, and running `stress --cpu 4 --timeout 120` confirmed real-time CPU utilization tracking up to `100.00%`.

---

## License

This project is licensed under the [MIT License](LICENSE) and is intended strictly for educational use in isolated lab environments.
