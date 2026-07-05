# Ansible Automation

This directory contains all Ansible-related infrastructure automation.

## Quick Start

Run a playbook:
```bash
ansible-playbook -i inventory/hosts playbooks/kali-update.yml
```

Or from the repository root:
```bash
cd ansible
ansible-playbook -i inventory/hosts playbooks/your-playbook.yml
```

## Directory Structure

- **`roles/`** - Reusable Ansible roles
  - `kali-guac/` - Kali Linux with Guacamole SSO integration
  
- **`playbooks/`** - Playbook files (24+ playbooks for various infrastructure tasks)
  
- **`inventory/`** - Ansible inventory files
  - `hosts` - Main inventory file with host definitions
  
- **`ansible.cfg`** - Ansible configuration file

## Available Roles

### kali-guac
Multi-user Kali Linux lab with Guacamole SSO integration.

**Files:**
- `roles/kali-guac/README.md` - Complete documentation
- `roles/kali-guac/example-range.yml` - Example Ludus range configuration
- `roles/kali-guac/tasks/main.yml` - Main role tasks
- `roles/kali-guac/defaults/main.yml` - Default variables
- `roles/kali-guac/meta/main.yml` - Role metadata

**Usage:**
```yaml
- name: Deploy Kali with Guacamole
  hosts: your_hosts
  roles:
    - kali-guac
  vars:
    # See roles/kali-guac/defaults/main.yml for available variables
    kali_users: ["student1", "student2"]
```

## Playbooks

### System Management
- `debian-update.yml` - Update Debian systems
- `kali-update.yml` - Update Kali systems
- `setup-ssh.yml` - SSH configuration

### Security Monitoring
- `wazuh.yml` - Wazuh security monitoring setup
- `wazuh-windows.yml` - Wazuh agent for Windows
- `sysmon.yml` - Sysmon event logging
- `simplerisk.yml` - SimpleRisk deployment
- `vectr.yml` - VECTR detection engineering platform
- `velociraptor-server.yml` - Velociraptor EDR server

### Infrastructure Services
- `jenkins.yml` - Jenkins CI/CD server
- `nfs.yml` - NFS server setup
- `wordpress.yml` - WordPress deployment
- `docker-ubuntu.yml` - Docker installation and setup

### System Configuration
- `xrdp.yml` - Remote desktop protocol setup
- `burp.yml` - Burp Suite installation

### Lab Environments
- `bb-game.yml` - Blackbox game environment
- `juicebox.yml` - Juicebox CTF lab
- `mainframe.yml` - Mainframe lab environment
- `deb-vintage-computer.yml` - Vintage computer simulation
- `deb-v2-vintage-computer.yml` - Version 2 vintage computer
- `cp-users-csv-linux.yml` - User import from CSV
- `cp-velociraptor-file.yml` - Velociraptor file operations
- `dock-*.yml` - Docker-related labs
- `master-playbook.yml` - Orchestrate multiple playbooks

See `playbooks/` directory for the complete list.

## Configuring Hosts

Edit `inventory/hosts` to define your infrastructure:

```ini
[all:vars]
ansible_user=your_user
ansible_password=your_password

[kali_servers]
kali1 ansible_host=192.168.1.100

[debian_servers]
debian1 ansible_host=192.168.1.101

[web_servers]
web1 ansible_host=192.168.1.102

[security_tools]
monitoring ansible_host=192.168.1.103
```

## Creating New Roles

1. Create a new role directory:
```bash
mkdir -p roles/my-role/{tasks,defaults,meta,templates}
```

2. Create the required files:
```bash
touch roles/my-role/tasks/main.yml
touch roles/my-role/defaults/main.yml
touch roles/my-role/meta/main.yml
```

3. Implement your role tasks and defaults

4. Create a README:
```bash
touch roles/my-role/README.md
```

5. Use in playbooks:
```yaml
- name: Deploy my role
  hosts: your_hosts
  roles:
    - my-role
```

## Creating New Playbooks

Create a new file in `playbooks/`:

```yaml
---
- name: My Playbook
  hosts: your_hosts
  become: yes
  
  roles:
    - role_name
    
  tasks:
    - name: Example task
      debug:
        msg: "Hello from playbook"
```

## Ansible Configuration

The `ansible.cfg` file configures:
- **inventory** - Location of inventory files (./inventory/hosts)
- **roles_path** - Location of roles (./roles)

Modify as needed for your environment.

## Tips & Best Practices

- Always test playbooks in a non-production environment first
- Use meaningful host group names in inventory
- Document variables in `roles/*/defaults/main.yml`
- Keep playbooks modular and reusable
- Use version control for all changes

## Resources

- [Ansible Documentation](https://docs.ansible.com/)
- [Ansible Best Practices](https://docs.ansible.com/ansible/latest/user_guide/playbooks_best_practices.html)
- [Ansible Galaxy](https://galaxy.ansible.com/)
