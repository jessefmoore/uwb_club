# Repository Structure

This repository has been reorganized to follow best practices for managing infrastructure-as-code projects with Ansible automation.

## Directory Layout

### `ansible/` - Ansible Automation
The primary automation directory containing all Ansible-related resources.

#### `ansible/roles/`
Reusable Ansible roles that can be used across multiple playbooks.

- **`kali-guac/`** - Kali Linux with Guacamole SSO integration
  - Provides per-student Guacamole users scoped to their own Kali instance
  - Example deployment: see `kali-guac/example-range.yml`
  - For detailed usage, see `kali-guac/README.md`

#### `ansible/playbooks/`
Playbook files organized by function. These playbooks orchestrate roles and tasks.

Common playbooks:
- **Infrastructure**: `jenkins.yml`, `nfs.yml`, `wordpress.yml`
- **Security Tools**: `wazuh.yml`, `sysmon.yml`, `vectr.yml`, `simplerisk.yml`
- **System Updates**: `kali-update.yml`, `debian-update.yml`
- **System Configuration**: `xrdp.yml`, `burp.yml`, `setup-ssh.yml`

#### `ansible/inventory/`
Ansible inventory files and host configurations.

- **`hosts`** - The primary inventory file defining managed hosts

#### `ansible/ansible.cfg`
Ansible configuration file with paths to inventory and roles.

### `tools/` - Security & Configuration Tools
Non-Ansible security tools and utilities.

- **`nessus/`** - Nessus vulnerability scanner configuration
- **`simplerisk/`** - SimpleRisk risk management platform
- **`wazuh/`** - Wazuh security monitoring and analytics
- **`velociraptor/`** - Velociraptor endpoint visibility platform

### `infrastructure/` - Lab & Environment Configurations
Configuration for specific lab environments and infrastructure setups.

- **`central-db-lab/`** - Central database lab environment
- **`win11/`** - Windows 11 lab configuration
- **`wordpress/`** - WordPress deployment configuration

### `utilities/` - Scripts & Helpers
Utility scripts and helper tools.

- **`bash/`** - Bash scripts for various automation tasks
- **`scripts/`** - Additional utility scripts (planned)

### `config/` - Configuration & Miscellaneous
Configuration files and other non-classified resources.

- **`PDP/`** - PDP-related configurations
- **`fun/`** - Fun/test configurations

### `docs/` - Documentation
Project documentation and guides.

- **`STRUCTURE.md`** - This file
- Future guides and documentation

### `files/` - Shared Files
Shared files used by playbooks and deployments.

## Running Playbooks

### With Ansible Config
To run playbooks using the ansible.cfg from this directory:

```bash
cd ansible
ansible-playbook playbooks/kali-update.yml -i inventory/hosts
```

Or from root with explicit paths:

```bash
cd ansible
ansible-playbook -i inventory/hosts playbooks/your-playbook.yml
```

### Example: Deploying Kali-Guac
```bash
cd ansible
ansible-playbook playbooks/your-kali-guac-playbook.yml
```

## Adding New Roles

To add a new reusable role:

1. Create a new directory under `ansible/roles/`
2. Follow Ansible role structure (tasks, defaults, meta, etc.)
3. Document the role in its README.md
4. Reference the role in playbooks under `ansible/playbooks/`

Example structure:
```
ansible/roles/my-new-role/
├── README.md
├── tasks/
│   └── main.yml
├── defaults/
│   └── main.yml
├── meta/
│   └── main.yml
└── templates/
```

## Migration Notes

This repository was recently reorganized from a flat structure to a hierarchical layout:

- All playbooks moved from root to `ansible/playbooks/`
- `ansible.cfg` and `hosts` moved to `ansible/` directory
- Tools consolidated under `tools/`
- Lab configs organized under `infrastructure/`
- Utility scripts organized under `utilities/`

The reorganization follows Ansible best practices and makes the repository more scalable and maintainable.
