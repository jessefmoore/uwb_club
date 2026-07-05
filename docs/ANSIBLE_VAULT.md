# Ansible Vault: Encrypting Sensitive Data

A best practice guide for securely managing passwords and secrets in Ansible playbooks using Ansible Vault encryption.

## Overview

**Ansible Vault** encrypts sensitive data (passwords, API keys, credentials) so they remain secure in version control and during playbook execution. This prevents secrets from being exposed in plain text in your repository or logs.

## Why Use Ansible Vault?

- ✅ **Never commit passwords to git** - Even if accidentally, encrypted files are unreadable
- ✅ **Safe version control** - Encrypted vault files can be safely committed and shared
- ✅ **Audit trail** - Track who modified what secrets
- ✅ **Separation of concerns** - Developers see playbooks, DevOps manages secrets
- ✅ **Best practice compliance** - Meets security standards and policies

## How It Works

Ansible Vault encrypts YAML files using AES-256 encryption. The vault password (which you set) is the only way to decrypt and view the contents.

```
Plaintext vault.yml → [Encrypt with vault password] → Encrypted vault.yml
                                                              ↓
                                                    Safe to commit to git
                                                    
Encrypted vault.yml → [Decrypt with vault password] → Plaintext (in memory only)
                                                        ↓
                                                   Used by Ansible
```

## Step 1: Create a Vault File

Create a new encrypted vault file with your passwords:

```bash
ansible-vault create ansible/vars/vault.yml
```

This opens your default editor. Add your secrets in YAML format:

```yaml
---
# Guacamole credentials
guac_password: "your_strong_guacamole_password"

# Kali-Guac admin user
kali_guac_admin_username: "jesse"
kali_guac_admin_password: "your_strong_admin_password"

# Student user passwords
kali_guac_password_prefix: "StrongStudentPrefix"
kali_guac_count: 15
```

When you save and exit:
- Vault prompts for a password to encrypt the file
- The file is encrypted and saved
- **DO NOT lose this vault password!**

## Step 2: Reference Vault Variables in Playbooks

In your Ludus range config or playbook, load the vault file and use the variables:

### Option A: Ludus Range Config

```yaml
# Deploy range with kali-guac using vault passwords
vars_files:
  - ansible/vars/vault.yml

ludus:
  - vm_name: "{{ range_id }}-guac"
    hostname: "{{ range_id }}-guac"
    template: debian-12-x64-server-template
    vlan: 10
    ip_last_octet: 50
    ram_gb: 8
    cpus: 4
    linux: true
    roles:
      - ludus_guacamole_server
      - kali-guac
    role_vars:
      guac_password: "{{ guac_password }}"
      kali_guac_admin_password: "{{ kali_guac_admin_password }}"
      kali_guac_password_prefix: "{{ kali_guac_password_prefix }}"
      kali_guac_count: "{{ kali_guac_count }}"

  # Kali clients...
  - vm_name: "{{ range_id }}-kali1"
    # ... rest of config
```

### Option B: Standalone Playbook

```yaml
---
- name: Deploy Kali with Guacamole
  hosts: guacamole_server
  
  vars_files:
    - ansible/vars/vault.yml
  
  roles:
    - role: ludus_guacamole_server
    - role: kali-guac
      vars:
        guac_password: "{{ guac_password }}"
        kali_guac_admin_password: "{{ kali_guac_admin_password }}"
        kali_guac_password_prefix: "{{ kali_guac_password_prefix }}"
        kali_guac_count: "{{ kali_guac_count }}"
```

## Step 3: Run Playbooks with Vault

### Method 1: Prompt for Vault Password (Recommended)

```bash
ansible-playbook playbook.yml --ask-vault-pass
```

Ansible will prompt you to enter the vault password interactively.

### Method 2: Store Password in a File

Create a secure password file (only you can read it):

```bash
echo "your_vault_password" > ~/.vault_pass
chmod 600 ~/.vault_pass
```

Then run with:

```bash
ansible-playbook playbook.yml --vault-password-file ~/.vault_pass
```

### Method 3: Use Environment Variable

```bash
export ANSIBLE_VAULT_PASSWORD_FILE=~/.vault_pass
ansible-playbook playbook.yml
```

## Step 4: Protect the Vault File

### Add to .gitignore

Prevent accidental commits of unencrypted vault files:

```bash
echo "ansible/vars/vault.yml" >> .gitignore
git add .gitignore
git commit -m "add vault.yml to gitignore"
```

### Encrypt Before Committing

Always ensure the vault file is encrypted before committing:

```bash
# Check if file is encrypted (starts with $ANSIBLE_VAULT;1.1;)
cat ansible/vars/vault.yml | head -1

# If not encrypted, encrypt it
ansible-vault encrypt ansible/vars/vault.yml
```

## Common Vault Operations

### View Vault File (Encrypted)

```bash
cat ansible/vars/vault.yml
# Output: $ANSIBLE_VAULT;1.1;AES256
# ........................... (encrypted content)
```

### View Vault File (Decrypted - One Time)

```bash
ansible-vault view ansible/vars/vault.yml
# (Prompts for vault password, displays unencrypted)
```

### Edit Vault File

```bash
ansible-vault edit ansible/vars/vault.yml
# (Opens editor with decrypted content, re-encrypts on save)
```

### Decrypt Vault File (Permanent)

```bash
ansible-vault decrypt ansible/vars/vault.yml
# WARNING: This removes encryption. Use carefully!
```

### Re-encrypt with New Password

```bash
ansible-vault rekey ansible/vars/vault.yml
# (Prompts for old password, then new password)
```

## Best Practices

### ✅ DO

- **Use strong vault passwords** - At least 16 characters, mix of letters/numbers/symbols
- **Use `--ask-vault-pass`** - Prompt for password interactively
- **Rotate vault passwords** regularly using `ansible-vault rekey`
- **Store vault passwords securely** - Use password managers, hardware tokens, or CI/CD secrets
- **Add vault.yml to .gitignore** - Prevent accidental commits
- **Document the vault structure** - Add comments explaining variables
- **Use separate vault files per environment** - Different passwords for dev/staging/prod
- **Audit vault access** - Track who knows the password

### ❌ DON'T

- **Commit unencrypted vault files** - Always encrypt before committing
- **Store vault passwords in code** - Never hardcode passwords anywhere
- **Share vault passwords via email/chat** - Use secure channels
- **Use weak vault passwords** - "password" or "123456" defeats the purpose
- **Store vault password in plaintext files** - If you must use a file, make it read-only (chmod 600)
- **Hardcode secrets in playbooks** - Always use vault variables

## Kali-Guac Example

Here's a complete example for the kali-guac role:

**Create vault file:**
```bash
ansible-vault create ansible/vars/vault.yml
```

**Add secrets:**
```yaml
---
guac_password: "SuperSecure@Guac123!Pass"
kali_guac_admin_password: "AdminPassword@2024!"
kali_guac_password_prefix: "StudentsPass@Time"
kali_guac_count: 15
```

**Use in range config:**
```yaml
vars_files:
  - ansible/vars/vault.yml

ludus:
  - vm_name: "{{ range_id }}-guac"
    roles:
      - ludus_guacamole_server
      - kali-guac
    role_vars:
      guac_password: "{{ guac_password }}"
      kali_guac_admin_password: "{{ kali_guac_admin_password }}"
      kali_guac_password_prefix: "{{ kali_guac_password_prefix }}"
      kali_guac_count: "{{ kali_guac_count }}"
```

**Deploy with vault:**
```bash
ludus deploy my-range --vault-password-file ~/.vault_pass
```

## Troubleshooting

### "Vault password not provided"
- Missing `--ask-vault-pass` or `--vault-password-file` flag
- Solution: Add the flag to your command

### "Decryption failed"
- Wrong vault password entered
- Solution: Try again or use `ansible-vault rekey` if you forgot it

### "No such file: vault.yml"
- Vault file doesn't exist or path is wrong
- Solution: Create it with `ansible-vault create` or check the path

### "Unexpected vault error"
- File might be corrupted or not actually encrypted
- Solution: Use `file ansible/vars/vault.yml` to check format

## Resources

- [Ansible Vault Documentation](https://docs.ansible.com/ansible/latest/user_guide/vault.html)
- [Ansible Best Practices - Secrets Management](https://docs.ansible.com/ansible/latest/user_guide/playbooks_best_practices.html)
