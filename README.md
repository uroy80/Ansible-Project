# Red Hat Ansible Automation — Course Project

> **Open Source Automation Course** — SRM Institute of Science and Technology, Kattankulathur

A complete Ansible Automation lab built on **5 AWS EC2 instances running Red Hat Enterprise Linux 10**, demonstrating every topic on the course syllabus end-to-end. One command (`ansible-playbook site.yml`) takes freshly-installed RHEL boxes and turns them into a fully configured web + database environment.

**Live welcome page:** [https://uroy80.github.io/Ansible-Project/](https://uroy80.github.io/Ansible-Project/)

---

## Project By

| Name | Registration No. |
|---|---|
| **Usham Roy** | RA2311003011574 |
| **Anwesha Roy** | RA2311003011847 |

**Under the guidance of:** Mr. Prabhakaran J, Assistant Professor, SRM Institute of Science and Technology, Kattankulathur, Chennai

---

## Lab Topology

| # | Role | Hostname | Public IP | Private IP |
|---|---|---|---|---|
| 1 | Ansible Controller | `control` | 13.232.217.24 | 172.31.39.14 |
| 2 | Web Server 1 | `web1` | 13.232.26.232 | 172.31.39.142 |
| 3 | Web Server 2 | `web2` | 3.108.190.133 | 172.31.41.151 |
| 4 | Database Server | `db1` | 13.233.93.41 | 172.31.33.9 |
| 5 | Generic Managed Node | `app1` | 15.207.87.214 | 172.31.40.207 |

All 5 nodes share VPC `172.31.0.0/16` in AWS region `ap-south-1` (Mumbai). The control node reaches managed nodes over **private IPs** for SSH/Ansible.

---

## Syllabus Coverage

| Topic | File / Location |
|---|---|
| Default `ansible.cfg` | [ansible/ansible.cfg](ansible/ansible.cfg) |
| Inventory management | [ansible/inventory.ini](ansible/inventory.ini) — 4 host groups + 2 parents |
| Variables | [ansible/group_vars/](ansible/group_vars/) (`all.yml`, `webservers.yml`, `dbservers.yml`) |
| Playbooks | [ansible/site.yml](ansible/site.yml), [ansible/playbooks/ping.yml](ansible/playbooks/ping.yml) |
| Roles & reusable automation | [ansible/roles/](ansible/roles/) — `common`, `web`, `db` |
| User management | `roles/common/tasks/main.yml` (loop over users) |
| Package installation | `dnf` tasks in all three roles |
| Service management | `service:` tasks in `web` and `db` roles |
| Web server deployment | `roles/web` (Apache HTTPD + content) |
| Database server setup | `roles/db` (MariaDB) |
| Templates | `roles/web/templates/index.html.j2` (Jinja2) |
| Handlers | `roles/web/handlers/main.yml` (Restart httpd) |
| Firewalld rules | `ansible.posix.firewalld` tasks in `web` and `db` |
| Collections | [ansible/requirements.yml](ansible/requirements.yml) — 3 collections |
| Ansible Tags | every task tagged; sliceable with `--tags` |
| Ansible Vault | [ansible/vault/secrets.yml](ansible/vault/secrets.yml) — AES-256 encrypted |

---

## Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/uroy80/Ansible-Project.git
cd Ansible-Project/ansible

# 2. Install required collections
ansible-galaxy collection install -r requirements.yml

# 3. Verify connectivity to all nodes
ansible all -m ping

# 4. Run the full automation
ansible-playbook site.yml
```

The vault password is `redhat` (stored in `.vault_pass` which is gitignored).

---

## Project Structure

```
Ansible-Project/
├── README.md                 ← this file
├── index.html                ← welcome website (deployed on GitHub Pages)
├── styles.css
├── assets/
│   ├── redhat-logo.svg
│   └── srm-logo.svg
└── ansible/
    ├── ansible.cfg           ← default config
    ├── inventory.ini         ← 5 hosts in 4 groups
    ├── requirements.yml      ← collections (ansible.posix, community.general, community.mysql)
    ├── site.yml              ← master playbook (3 plays)
    ├── DEMO.md               ← extended demo script
    ├── .gitignore
    ├── group_vars/
    │   ├── all.yml           ← variables for every host
    │   ├── webservers.yml    ← variables for web servers
    │   └── dbservers.yml     ← variables for database servers
    ├── playbooks/
    │   └── ping.yml          ← simple connectivity check
    ├── roles/
    │   ├── common/           ← users, packages, sudoers, firewalld install
    │   │   ├── defaults/main.yml
    │   │   ├── tasks/main.yml
    │   │   └── meta/main.yml
    │   ├── web/              ← httpd, template, handler, firewalld rules
    │   │   ├── defaults/main.yml
    │   │   ├── tasks/main.yml
    │   │   ├── handlers/main.yml
    │   │   ├── templates/index.html.j2
    │   │   ├── files/styles.css
    │   │   ├── files/assets/{redhat-logo.svg,srm-logo.svg}
    │   │   └── meta/main.yml
    │   └── db/               ← mariadb-server, vault-driven root password, app DB+user
    │       ├── tasks/main.yml
    │       ├── handlers/main.yml
    │       └── meta/main.yml
    └── vault/
        └── secrets.yml       ← AES-256 encrypted; contains DB credentials
```

---

# Complete Command Reference

Every command needed for the live demo, organized by topic.

## Login & Setup

```bash
# SSH into the control node
ssh -i ~/Desktop/aws.pem ec2-user@13.232.217.24

# Move to the project
cd ~/ansible

# Show the project layout
tree -L 2 -I 'collections|__pycache__|fact_cache'
```

## 1. Configuration (`ansible.cfg`)

```bash
cat ansible.cfg
```

## 2. Inventory Management

```bash
# View raw inventory
cat inventory.ini

# Visualize the inventory tree
ansible-inventory --graph

# Dump all variables for a single host
ansible-inventory --host web1
ansible-inventory --host db1
```

## 3. Variables

```bash
cat group_vars/all.yml
cat group_vars/webservers.yml
cat group_vars/dbservers.yml
```

## 4. Connectivity & Ad-Hoc Commands

```bash
# Ping every host
ansible all -m ping

# Run a command on every host
ansible all -a "uptime"
ansible all -a "hostname"

# Target a single group
ansible webservers -a "systemctl is-active httpd"
ansible dbservers  -a "systemctl is-active mariadb"

# Use a module directly (no playbook)
ansible webservers -b -m service -a "name=httpd state=started"
ansible all -m setup | head -50      # show all gathered facts
```

## 5. Ansible Vault

```bash
# View encrypted ciphertext
cat vault/secrets.yml

# Decrypt and view
ansible-vault view vault/secrets.yml

# Edit in place (re-encrypts on save)
ansible-vault edit vault/secrets.yml

# Encrypt a new file
ansible-vault encrypt myfile.yml

# Decrypt permanently (do not commit!)
ansible-vault decrypt vault/secrets.yml

# Re-key with a new password
ansible-vault rekey vault/secrets.yml

# Run a playbook prompting for vault password
ansible-playbook site.yml --ask-vault-pass
```

## 6. Collections

```bash
# Install collections from requirements
ansible-galaxy collection install -r requirements.yml

# Force reinstall (after changing requirements.yml)
ansible-galaxy collection install -r requirements.yml --force

# List installed collections
ansible-galaxy collection list

# Filter to ours
ansible-galaxy collection list | grep -E "ansible.posix|community.general|community.mysql"
```

## 7. Roles

```bash
# View role structure
tree roles -L 3

# Inspect each role
cat roles/common/tasks/main.yml
cat roles/common/defaults/main.yml
cat roles/web/tasks/main.yml
cat roles/web/handlers/main.yml
cat roles/web/templates/index.html.j2 | head -40
cat roles/db/tasks/main.yml
```

## 8. Playbooks

```bash
# Run the master playbook (everything)
ansible-playbook site.yml

# Syntax check before running
ansible-playbook site.yml --syntax-check

# Dry run (no changes)
ansible-playbook site.yml --check

# Show all tags available
ansible-playbook site.yml --list-tags

# Show every task that will run
ansible-playbook site.yml --list-tasks

# Limit to specific hosts
ansible-playbook site.yml --limit web1
ansible-playbook site.yml --limit webservers
ansible-playbook site.yml --limit '!dbservers'

# Verbose output for debugging
ansible-playbook site.yml -v
ansible-playbook site.yml -vvv     # very verbose (SSH details)

# Run the simple ping playbook
ansible-playbook playbooks/ping.yml
```

## 9. Tags (Selective Execution)

```bash
# Run a single tag
ansible-playbook site.yml --tags users
ansible-playbook site.yml --tags packages
ansible-playbook site.yml --tags firewall
ansible-playbook site.yml --tags vault
ansible-playbook site.yml --tags web
ansible-playbook site.yml --tags db
ansible-playbook site.yml --tags template

# Combine multiple tags
ansible-playbook site.yml --tags web,db
ansible-playbook site.yml --tags users,firewall

# Skip tags
ansible-playbook site.yml --skip-tags db

# Dry run with tags
ansible-playbook site.yml --tags firewall --check
```

## 10. Handlers (Live Demo)

```bash
# 1. Edit the template
sed -i 's/Welcome to/Welcome Sir to/' roles/web/templates/index.html.j2

# 2. Re-run web tag — handler "Restart httpd" fires
ansible-playbook site.yml --tags web

# 3. Verify from terminal
curl -s http://172.31.39.142/ | grep -o "Welcome [A-Za-z]* to"

# 4. Revert
sed -i 's/Welcome Sir to/Welcome to/' roles/web/templates/index.html.j2
ansible-playbook site.yml --tags web
```

## 11. Verification (From Terminal)

```bash
# Web servers — fetch the rendered page
curl -s http://172.31.39.142/ | head -20
curl -sI http://172.31.39.142/        # HTTP headers only

# Confirm all 5 nodes are listed in the rendered page
curl -s http://172.31.39.142/ | grep -E "13\.232|3\.108|13\.233|15\.207" | head

# Database — show the database, user, and verify vault credentials worked
ansible db1 -b -a "mysql -e 'SHOW DATABASES;'"
ansible db1 -b -a "mysql -e 'SELECT User,Host FROM mysql.user;'"
ansible db1 -b -a "mysql -e 'SHOW GRANTS FOR appuser@\"%\"'"

# Users — confirm created on every node
ansible all -a "id ansibleadmin"
ansible all -a "id devops"
ansible all -a "id appuser"

# Firewalld — show open services per group
ansible webservers -b -a "firewall-cmd --list-services"
ansible dbservers  -b -a "firewall-cmd --list-services"

# Services running
ansible webservers -a "systemctl is-active httpd"
ansible dbservers  -a "systemctl is-active mariadb"

# Disk + memory snapshot
ansible all -a "df -h /"
ansible all -a "free -h"
```

## 12. Useful One-Liners

```bash
# Reboot every managed node
ansible managed -b -m reboot

# Install a package across all hosts on the fly
ansible all -b -m dnf -a "name=htop state=present"

# Copy a local file to every host
ansible all -b -m copy -a "src=./localfile.txt dest=/tmp/localfile.txt"

# Start a service everywhere it exists
ansible managed -b -m service -a "name=chronyd state=started enabled=true"

# Gather facts only
ansible all -m gather_facts

# Show specific facts
ansible all -m setup -a "filter=ansible_distribution*"
ansible all -m setup -a "filter=ansible_default_ipv4"

# Check Ansible version
ansible --version
ansible-playbook --version
```

---

## How the Welcome Page Builds the "All Nodes" Table

The deployed page on web1/web2 uses Ansible's inventory data at template-render time:

```jinja
{% for h in groups['all'] | sort %}
<tr>
    <td><strong>{{ h }}</strong></td>
    <td>{{ hostvars[h]['node_label'] }}</td>
    <td><code>{{ hostvars[h]['public_ip'] }}</code></td>
    <td><code>{{ hostvars[h]['ansible_host'] }}</code></td>
</tr>
{% endfor %}
```

No JavaScript fetched the data — Ansible iterated `groups['all']` and read each host's variables from `hostvars[]` when rendering the template. The current host's row gets a `[ this host ]` badge via `{% if h == inventory_hostname %}`.

---

## Architecture

```
                    ┌──────────────────────────────────────┐
                    │   You (laptop @ 59.152.80.69)        │
                    └──────────────┬───────────────────────┘
                                   │ SSH (port 22)
                                   ▼
                    ┌──────────────────────────────────────┐
                    │   Control Node (13.232.217.24)       │
                    │   - Ansible Core 2.16                │
                    │   - Inventory + playbooks            │
                    │   - Vault password file              │
                    └──────────────┬───────────────────────┘
                                   │ SSH over private IPs (172.31.0.0/16)
                  ┌────────────────┼────────────────┬────────────────┐
                  ▼                ▼                ▼                ▼
            ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
            │  web1    │    │  web2    │    │  db1     │    │  app1    │
            │  httpd   │    │  httpd   │    │  mariadb │    │ baseline │
            │  + page  │    │  + page  │    │  +vault  │    │   only   │
            └──────────┘    └──────────┘    └──────────┘    └──────────┘
              :80,:443        :80,:443         :3306          (managed)
```

---

## License

MIT — coursework demonstration project.

---

## Acknowledgements

- **Red Hat** — for [Ansible](https://www.ansible.com/) and the open-source Red Hat Display + Red Hat Text typefaces used in the welcome page
- **SRM Institute of Science and Technology** — Open Source Automation course
- **Mr. Prabhakaran J** — for guidance throughout the project

---

*Built for academic demonstration. Lab nodes were temporary AWS EC2 instances and are torn down after evaluation.*
