# PrestaShop deployment with Ansible

This project automates the deployment of a PrestaShop environment on two Ubuntu virtual machines using Ansible.

## Infrastructure

The deployment uses two servers:

- **webserver**: hosts Apache, PHP, and PrestaShop
- **dbserver**: hosts MariaDB

## Project structure

```text
prestashop-ansible/
├── ansible.config
├── group_vars/
│   └── all.yml
├── inventory.ini
├── roles/
│   ├── db/
│   │   ├── handlers/
│   │   │   └── main.yml
│   │   ├── tasks/
│   │   │   └── main.yml
│   │   ├── templates/
│   │   │   └── main.yml
│   │   └── vars/
│   │       └── main.yml
│   └── web/
│       ├── handlers/
│       │   └── main.yml
│       ├── tasks/
│       │   └── main.yml
│       ├── templates/
│       │   └── apache.conf.j2
│       └── vars/
│           └── main.yml
├── site.yml
└── test-results.txt
```

## Inventory

The `inventory.ini` file contains the two target machines:

```ini
[web]
webserver ansible_host=192.168.56.101 ansible_user=vboxuser

[db]
dbserver ansible_host=192.168.56.102 ansible_user=vboxuser
```

## Variable files

Global variables are stored in:

```text
group_vars/all.yml
```

Role-specific variables are stored in:

```text
roles/db/vars/main.yml
roles/web/vars/main.yml
```

## Roles

### DB role

Path:

```text
roles/db/
```

Main task file:

```text
roles/db/tasks/main.yml
```

This role:
- installs MariaDB packages
- starts and enables MariaDB
- configures MariaDB to listen on all interfaces
- installs the Python MySQL driver
- creates the PrestaShop database
- creates the database user
- opens port `3306` if UFW is active

Handler file:

```text
roles/db/handlers/main.yml
```

Template/other files present:

```text
roles/db/templates/main.yml
```

### Web role

Path:

```text
roles/web/
```

Main task file:

```text
roles/web/tasks/main.yml
```

This role:
- installs Apache, PHP, and required packages
- starts and enables Apache
- opens port `80` if UFW is active
- downloads the PrestaShop archive
- creates the destination directory
- extracts the archive
- deploys the Apache configuration
- enables the website
- disables the default Apache site
- enables the Apache rewrite module
- sets file ownership

Handler file:

```text
roles/web/handlers/main.yml
```

Template used for Apache configuration:

```text
roles/web/templates/apache.conf.j2
```

## Main playbook

The orchestration playbook is:

```text
site.yml
```

It applies:
- the `db` role to the database server
- the `web` role to the web server

## Execution steps

### 1. Verify SSH connectivity

Before running the playbook, test connectivity with:

```bash
ansible all -i inventory.ini -m ping -k
```

### 2. Run the playbook

Execute the deployment with:

```bash
ansible-playbook -i inventory.ini site.yml -k
```

The `-k` option prompts for the SSH password.

## Important configuration note

For MariaDB, Unix socket authentication was used in the Ansible tasks:

```yaml
login_unix_socket: /run/mysqld/mysqld.sock
```

This avoids authentication errors for the MariaDB root account on Ubuntu.

## Test results

The logs of the executed tests are saved in:

```text
test-results.txt
```

These logs include:
- connectivity tests with Ansible ping
- playbook execution results
- deployment validation output

## Functional result

The playbook executed successfully on both servers:

- `dbserver`: configured successfully
- `webserver`: configured successfully

This confirms that the deployment scripts are functional.

## Packaging

To create the final archive for submission:

```bash
zip -r prestashop-ansible.zip prestashop-ansible
```

## How to run

```bash
cd /mnt/c/Users/Vivobook/prestashop-ansible
ansible all -i inventory.ini -m ping -k
ansible-playbook -i inventory.ini site.yml -k
```

Then open:

```text
http://192.168.56.101
```

### Notes
- `inventory.ini` contains the target servers.
- `site.yml` is the main playbook.
- `-k` prompts for the SSH password.
- Test results can be saved in `test-results.txt`.

### verify
http://192.168.56.101 