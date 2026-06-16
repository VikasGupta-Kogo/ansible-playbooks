# ansible-playbooks

Ansible playbooks collection for infrastructure automation.

## 📁 Structure

```
ansible-playbooks/
├── site.yml          # Main playbook – basic system setup
├── inventory.ini     # Inventory file (host definitions)
└── README.md
```

## 🚀 Quick Start

1. **Edit inventory** – Add your target hosts to `inventory.ini`:

   ```ini
   [webservers]
   web01.example.com

   [databases]
   db01.example.com
   ```

2. **Run the playbook**:

   ```bash
   ansible-playbook -i inventory.ini site.yml
   ```

3. **Run with tags** (run only specific sections):

   ```bash
   ansible-playbook -i inventory.ini site.yml --tags packages
   ansible-playbook -i inventory.ini site.yml --tags users
   ```

## 🔧 What This Playbook Does

| Task                | Description                                     |
|---------------------|-------------------------------------------------|
| **Update apt cache** | Refreshes package index (Debian/Ubuntu)         |
| **Install packages** | Installs vim, git, curl, htop, unzip            |
| **Set timezone**     | Configures system timezone (default: UTC)       |
| **Ensure SSH**       | Ensures SSH service is running and enabled      |
| **Create admin**     | Creates admin group and a deploy user           |
| **Host info**        | Prints hostname, OS, architecture, and RAM      |

## 📋 Requirements

- Ansible 2.9+
- Python 3 on target hosts
- SSH access to target hosts

## 🏷️ Tags

Use `--tags` or `--skip-tags` to run specific parts:

- `packages` — Package installation tasks
- `update`   — Cache update tasks
- `timezone` — Timezone configuration
- `ssh`      — SSH service tasks
- `users`    — User and group creation
- `info`     — Host information debug output
