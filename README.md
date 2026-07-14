# devops-user

Ansible playbooks to bootstrap a hardened `devops` user on target hosts: create the user with sudo/wheel privileges, then lock down SSH to key-only authentication.

## Repository structure

```
.
├── files/
│   └── devops.pub          # Public SSH key deployed to the devops user
├── hosts.yml                # Inventory file
├── playbooks/
│   ├── create-user.yml      # Creates the devops user and grants admin privileges
│   └── secure-ssh.yml       # Installs SSH key and disables password auth
└── secret.yml                # Vault-encrypted variables (e.g. devops user password)
```

## Prerequisites

- Ansible >= 2.14
- `ansible.posix` collection (used by `secure-ssh.yml` for the `authorized_key` module):
  ```bash
  ansible-galaxy collection install ansible.posix
  ```
- SSH access to target hosts with a privileged account (for `become`)
- Your public key placed at `files/devops.pub`

## Inventory

Edit `hosts.yml` with your target hosts, e.g.:

```yaml
all:
  hosts:
    server1:
      ansible_host: 192.168.1.10
      ansible_user: ubuntu
```

## Secrets

`secret.yml` should hold sensitive variables (e.g. the devops user password) and is expected to be encrypted with Ansible Vault:

```bash
ansible-vault encrypt secret.yml
```

Reference it from a playbook or `group_vars`, and run playbooks with `--ask-vault-pass` or `--vault-password-file`.

**Note:** `create-user.yml` currently hardcodes the password inline (`'devops_password' | password_hash('sha512')`). This should be moved into `secret.yml` as a vaulted variable instead of being committed in plaintext.

## Playbooks

### 1. `create-user.yml`
Creates a `devops` user on all target hosts:
- Creates the user with a home directory and `/bin/bash` shell
- Sets a password (hashed with SHA-512)
- Adds the user to the OS-appropriate admin group (`sudo` on Debian/Ubuntu, `wheel` on RHEL/CentOS)

```bash
ansible-playbook -i hosts.yml playbooks/create-user.yml --ask-become-pass
```

### 2. `secure-ssh.yml`
Hardens SSH access for the `devops` user:
- Creates `~/.ssh` with `0700` permissions
- Installs the public key from `files/devops.pub` into `authorized_keys` (`0600` permissions)
- Disables password and challenge-response authentication in `sshd_config`
- Enables public key authentication
- Restarts the `ssh` service (Debian/Ubuntu only — extend the `when` condition for other distros)

```bash
ansible-playbook -i hosts.yml playbooks/secure-ssh.yml --ask-become-pass
```

> ⚠️ **Run `create-user.yml` before `secure-ssh.yml`.** The SSH hardening playbook disables password auth, so make sure the public key is successfully installed and tested (in a separate session) before password login is disabled — otherwise you risk locking yourself out.

## Recommended run order

```bash
ansible-playbook -i hosts.yml playbooks/create-user.yml --ask-become-pass
ansible-playbook -i hosts.yml playbooks/secure-ssh.yml --ask-become-pass
```
