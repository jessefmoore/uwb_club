# UWB CCDC Club - Infrastructure & Security Automation

Repository for UWB Cyber Defense Club infrastructure automation, lab environments, and security tool configurations.

**Contact:** dfir-jesseee on Discord

## Quick Start

### Running Ansible Playbooks
```bash
cd ansible
ansible-playbook -i inventory/hosts playbooks/your-playbook.yml
```

### Key Playbooks
- **Kali Updates**: `playbooks/kali-update.yml`
- **Debian Updates**: `playbooks/debian-update.yml`
- **Security Monitoring**: `playbooks/wazuh.yml`, `playbooks/sysmon.yml`
- **Web Services**: `playbooks/jenkins.yml`, `playbooks/wordpress.yml`

## Repository Structure

The repository is organized into logical sections:

```
.
├── ansible/                    # All Ansible automation
│   ├── roles/                 # Reusable Ansible roles
│   │   └── kali-guac/        # Kali + Guacamole SSO
│   ├── playbooks/             # 24+ playbook files
│   ├── inventory/             # Inventory files
│   └── ansible.cfg            # Ansible configuration
├── tools/                     # Security and config tools
├── infrastructure/            # Lab environments
├── utilities/                 # Scripts and utilities
├── docs/                      # Documentation
└── files/                     # Shared files
```

**Full details:** [docs/STRUCTURE.md](docs/STRUCTURE.md)

## Available Roles

### kali-guac
Kali Linux with Guacamole SSO integration for multi-user lab access.
- **Usage:** See `ansible/roles/kali-guac/README.md`
- **Example:** `ansible/roles/kali-guac/example-range.yml`

## Available Playbooks (24+)

### System Updates
- `debian-update.yml` - Update Debian systems
- `kali-update.yml` - Update Kali systems

### Security Tools & Monitoring
- `wazuh.yml`, `wazuh-windows.yml` - Wazuh endpoint protection
- `sysmon.yml` - Sysmon event logging
- `simplerisk.yml` - SimpleRisk management
- `vectr.yml` - VECTR detection engineering
- `velociraptor-server.yml` - Velociraptor EDR

### Infrastructure & Services
- `jenkins.yml` - CI/CD automation
- `nfs.yml` - NFS service
- `wordpress.yml` - WordPress deployment
- `docker-ubuntu.yml` - Docker containers

### System Configuration
- `xrdp.yml` - Remote desktop
- `burp.yml` - Burp Suite
- `setup-ssh.yml` - SSH hardening

### Lab Environments
- `bb-game.yml`, `juicebox.yml`, `mainframe.yml`
- `deb-vintage-computer.yml` - Vintage system lab

See `ansible/playbooks/` for the complete list.

## Configuration

### Inventory
Edit `ansible/inventory/hosts` to define your target hosts:
```ini
[web_servers]
web1.example.com

[security_tools]
monitoring.example.com
```

### Ansible Settings
Configured in `ansible/ansible.cfg`:
- `inventory` - Points to `./inventory/hosts`
- `roles_path` - Points to `./roles`

## Contributing

To add new infrastructure:

1. **New role?** Create under `ansible/roles/my-role/`
2. **New playbook?** Create under `ansible/playbooks/my-playbook.yml`
3. Follow Ansible best practices
4. Document your additions
5. Test before committing

## Resources

- [Ansible Documentation](https://docs.ansible.com/)
- [Ansible Galaxy](https://galaxy.ansible.com/)
- [Repository Structure](docs/STRUCTURE.md)

## License

See [LICENSE](LICENSE) for details.
