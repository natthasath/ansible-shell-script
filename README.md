# 🎉 Ansible Shell Script

Ansible is an open-source IT automation engine that installs nothing on targets. This repository packages ready-to-run playbooks and roles for bootstrapping Ubuntu hosts, managing local users, and automating WordPress maintenance—idempotent, agentless, and driven entirely from YAML.

![platform](https://img.shields.io/badge/platform-ubuntu%20%7C%20debian-lightgrey)
![license](https://img.shields.io/github/license/natthasath/ansible-shell-script)
![last-commit](https://img.shields.io/github/last-commit/natthasath/ansible-shell-script)

![banner](./images/banner.svg)

### ✨ Features

- Baseline package provisioning for Ubuntu hosts
- Local user lifecycle: create, reset password, delete
- Disk usage and OS fact reporting
- Outbound SMTP (port 587) egress check
- Remote `git pull` automation
- WordPress export (plugins, core version, users, menu items) and `wp-cli` install
- Secret management via Ansible Vault

### 🧊 Folder Structure

```
ansible/
├── ansible.cfg              # inventory, roles_path, ssh tuning
├── collections/             # Galaxy collection requirements
├── inventory/
│   ├── hosts.ini             # host inventory (copy from hosts.ini.example)
│   └── group_vars/
│       ├── all/
│       └── servers.yml       # become vars (copy from servers.yml.example)
├── playbooks/
│   ├── hello.yml             # sanity check
│   ├── docker/               # docker checks (WIP)
│   ├── ubuntu/                # base, user mgmt, disk, egress, OS checks
│   └── wordpress/            # wp-cli, plugin/user/menu/version export
├── roles/
│   ├── docker/
│   ├── ubuntu/                # user_create, user_delete, user_password
│   └── wordpress/
└── export/                   # WordPress export output (plugin/user/menu/version)
```

### ✅ Requirements

| Requirement | Purpose |
| --- | --- |
| Python 3, `python3-venv`, `pipx` | Run Ansible via an isolated pipx environment |
| `sshpass` | Password-based SSH fallback |
| Collections in `collections/requirements.yml` | Modules used by the playbooks/roles |

### 🚀 Installation

```shell
sudo apt update
sudo apt install -y python3 python3-venv pipx sshpass

pipx ensurepath
. ~/.profile 2>/dev/null || . ~/.bashrc
export PATH="$PATH:$HOME/.local/bin"

pipx install --include-deps ansible
pipx inject ansible passlib
ansible --version
```

```shell
cd ansible
ansible-galaxy collection install -r collections/requirements.yml --force
```

> All commands below assume the working directory is `ansible/` (where `ansible.cfg` lives).

### ⚙️ Configuration

```shell
cp inventory/group_vars/servers.yml.example inventory/group_vars/servers.yml
cp inventory/hosts.ini.example inventory/hosts.ini
```

Edit `inventory/hosts.ini` to add hosts under the `[dev]` / `[prod]` groups, and set the become password in `inventory/group_vars/servers.yml`.

### 🔑 Credentials

```shell
# Generate an SSH key on the control node
test -f ~/.ssh/id_ed25519 || ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519
ssh-keygen -lf ~/.ssh/id_ed25519.pub

# Copy it to a target host
ssh-copy-id -p 22 admin@10.10.10.10
ssh -p 22 admin@10.10.10.10 'echo OK && hostname && exit'

# Verify it landed correctly
ls -ld ~/.ssh
ls -l ~/.ssh/authorized_keys
```

To keep `servers.yml` secrets encrypted at rest:

```shell
ansible-vault encrypt inventory/group_vars/servers.yml
ansible servers -m ping -o --ask-vault-pass
```

### 🏆 Usage

```shell
# Connectivity checks
ansible local -m ping -o
ansible all -m ping -o
ansible-inventory --graph
ansible servers -m ping -o

# Sanity check playbook (hello + uptime)
ansible-playbook playbooks/hello.yml -l dev
```

| Task | Command |
| --- | --- |
| Install base packages | `ansible-playbook playbooks/ubuntu/base.yml --tags packages -l prod` (or `-l dev`, add `--check` for a dry run) |
| Create user | `ansible-playbook playbooks/ubuntu/user_create.yml -l dev -e create_user_name=username -e create_user_password_plain='changeme'` |
| Reset user password | `ansible-playbook playbooks/ubuntu/user_password.yml -l dev -e target_user=username -e new_password_plain='P@55w0rd' -e force_expire=true -e unlock_account=true` |
| Delete user | `ansible-playbook playbooks/ubuntu/user_delete.yml -l dev -e delete_user_name=username` |
| Git pull on remote host | `ansible-playbook playbooks/ubuntu/git_pull.yml -l dev -e repo_url=https://github.com/natthasath/ispconfig-shell-script.git -e repo_dest=/home/username/ispconfig-shell-script` |
| Disk usage report | `ansible-playbook playbooks/ubuntu/disk_report.yml -l dev` |
| Check egress 587 | `ansible-playbook playbooks/ubuntu/check_egress_587.yml -l dev` |
| Check OS facts | `ansible-playbook playbooks/ubuntu/check_os.yml -l dev` |
| Export WordPress plugins | `ansible-playbook playbooks/wordpress/wp_plugin_list.yml -l dev` → `export/plugin/` |
| Export WordPress core version | `ansible-playbook playbooks/wordpress/wp_core_version.yml -l dev` → `export/version/` |
| Export WordPress users | `ansible-playbook playbooks/wordpress/wp_user_list.yml -l dev` → `export/user/` |
| Export WordPress menu items | `ansible-playbook playbooks/wordpress/wp_menu_item_list.yml -l dev` → `export/menu/` |
| Install wp-cli | `ansible-playbook playbooks/wordpress/wp_cli_install.yml -l dev` |

### 📜 License

This project is licensed under the [MIT License](LICENSE).
