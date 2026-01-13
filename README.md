# Zabbix 7.0 LTS Ansible Playbook (Ubuntu 24.04)

This repository contains a **standalone Ansible playbook** for installing and configuring **Zabbix 7.0 LTS** (server, frontend, and agent) on **Ubuntu 24.04**, using **MySQL**, **Nginx**, and **PHP-FPM**.

The playbook is designed to be run directly without any external role dependencies, git pulls, or additional scaffolding.

---

## Scope and Intent

This playbook:

- Installs the official Zabbix 7.0 repository
- Installs Zabbix server, frontend, and agent packages
- Installs and configures a local MySQL database for Zabbix
- Imports the initial Zabbix schema and data
- Configures the Zabbix server database connection
- Configures the Zabbix Nginx frontend
- Enables and starts all required services

It is **geared toward the author’s specific setup and preferences**, but it intentionally avoids hard-coding host-specific assumptions so that it should remain **portable and reusable** across similar Ubuntu 24.04 systems.

---

## Official Documentation Alignment

This playbook follows the **official Zabbix installation instructions** for:

- Zabbix 7.0 LTS
- Ubuntu 24.04
- MySQL database backend
- Nginx web frontend

Reference:

https://www.zabbix.com/download

The task order and configuration steps intentionally mirror the upstream documentation to reduce surprises and make troubleshooting straightforward.

---

## Repository Layout

```
.
├── zabbix70-ubuntu2404.yml   # Main standalone Ansible playbook
├── inventory/
│   └── hosts.ini             # Inventory file (you must edit this)
├── README.md
└── LICENSE
```

---

## Prerequisites

- Ansible **2.16.3**
- Ubuntu **24.04** target host(s)
- SSH access to the target host
- An unprivileged user with sudo access on the target host

---

## Inventory Configuration (Required)

Before running the playbook, **you must update**:

```
inventory/hosts.ini
```

to point at your actual target host(s).

Example:

```ini
[zabbix]
myserver ansible_host=192.0.2.10
```

If you skip this step, the playbook will not run against the intended system.

---

## Running the Playbook

The playbook is intended to be run remotely over SSH.

Example invocation:

```bash
ansible-playbook -i inventory/hosts.ini zabbix70-ubuntu2404.yml   --extra-vars "zabbix_db_password='CHANGE_ME' zabbix_frontend_server_name=myhostname"   -K -u unprivileged-username
```

Notes:

- `zabbix_db_password` is required and sets the MySQL password for the Zabbix database user
- `zabbix_frontend_server_name` controls the `server_name` value in the Nginx config
- `-K` prompts for the sudo password on the remote host
- The playbook assumes a **local MySQL server** on the Zabbix host

---

## Web Interface Access

After a successful run, the Zabbix web interface should be available at:

```
http://<server_name>:8080/
```

(or using the host IP address if DNS is not configured).

### Default Zabbix Credentials

On first login:

- **Username:** `Admin`
- **Password:** `zabbix`

You should change these credentials immediately after logging in.

---

## Idempotency and Safety

The playbook:

- Is safe to re-run
- Detects whether the Zabbix database schema has already been imported
- Avoids re-importing schema data if tables already exist
- Uses service enablement rather than one-shot starts

---

## License

This project is licensed under the **GNU General Public License v3.0 (GPLv3)**.

See the `LICENSE` file for full terms.
