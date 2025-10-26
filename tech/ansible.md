# Ansible Wiki

## Core Concepts

### Inventory Hierarchy
```yaml
all:                           # Top-level (implicit, always exists)
  children:                    # Groups are "children" of all
    webservers:                # Your group name
      hosts:                   # Hosts in this group
        linode-agent:           # A host
          ansible_user: truck  # Host-specific vars
      vars:                    # Variables for ALL hosts in group
        ansible_python_interpreter: /usr/bin/python3
```

**Key Points:**
- `children:` contains groups
- `hosts:` contains individual servers
- `vars:` contains variables
- At host level, `vars:` is optional (can put variables directly)

### Targeting in Playbooks
```yaml
# Target a group
- hosts: webservers

# Target a specific host
- hosts: linode-agent

# Target everything
- hosts: all

# Target multiple groups
- hosts: webservers,databases

# Target with patterns
- hosts: linode-*
```

**You CANNOT target:**
- `children` (it's just YAML syntax, not a target)

### The "hosts" Confusion

**In inventory (YAML structure key):**
```yaml
webservers:
  hosts:        # ← Just syntax: "here are the hosts"
    server1:
```

**In playbook (targeting keyword):**
```yaml
- hosts: webservers  # ← "Run on the webservers group"
```

Same word, different meanings!

### Magic Variables

- `inventory_hostname` - Host/IP from inventory file
- `ansible_host` - Actual connection target (if different from inventory_hostname)
- `ansible_user` - User for SSH connection
- `groups['groupname']` - List of hosts in a group
- `hostvars[hostname]` - Access another host's variables
- `playbook_dir` - Directory containing the playbook
- `ansible_user_dir` - Home directory of remote user

### Variable Precedence (Low to High)

1. SSH config (lowest)
2. Ansible defaults
3. Group vars (vars files, group_vars/)
4. Host vars (in inventory)
5. Extra vars (`-e` on command line) (highest)

**Example:**
```yaml
# vars.yml
ansible_user: default_user    # Lowest priority

# inventory.yml
webservers:
  vars:
    ansible_user: web_user    # Medium priority
  hosts:
    server1:
      ansible_user: specific  # Highest - THIS WINS
```

**Host vars always beat group vars!**

## Multiple Plays Pattern

**Game changer!** Run different tasks with different contexts in one playbook:
```yaml
---
# Play 1: Local tasks (as your user)
- name: Prepare local environment
  hosts: localhost
  connection: local
  tasks:
    - name: Generate SSH key
      ...

# Play 2: Remote tasks (as root)
- name: Bootstrap server
  hosts: bootstrap
  remote_user: root
  tasks:
    - name: Create user
      ...

# Play 3: Back to local (as your user)
- name: Update local config
  hosts: localhost
  connection: local
  tasks:
    - name: Update known_hosts
      ...
```

**Benefits:**
- ✅ No `become: no` needed everywhere
- ✅ Clear separation of concerns
- ✅ Natural privilege context per play
- ✅ Easier to read and maintain

## SSH Config Integration

Ansible uses your system SSH client, so SSH config works automatically!

**~/.ssh/config:**
```
Host linode-agent
    HostName linode-ip
    User truck
    IdentityFile ~/.ssh/linode-agent-ed25519
```

**Minimal inventory:**
```yaml
webservers:
  hosts:
    linode-agent:   # SSH config handles the rest!
```

**Override when needed:**
```yaml
webservers:
  hosts:
    linode-agent:
      ansible_user: different_user  # Overrides SSH config
```

**Test what SSH config resolves to:**
```bash
ssh -G linode-agent
```

## Bootstrap Workflow Pattern

### Three-Playbook Structure

**1. Generate Bootstrap Key (One-Time)**
```yaml
- hosts: localhost
  connection: local
  tasks:
    - name: Generate root SSH key
      ansible.builtin.command: ssh-keygen ...
```

**2. Accept Host Keys (Per-Server)**
```yaml
- hosts: bootstrap
  connection: local
  tasks:
    - name: Scan and accept host keys
      ansible.builtin.command: ssh-keyscan {{ inventory_hostname }}
```

**3. Bootstrap Server (Per-Server)**
```yaml
# Play 1: Local prep
- hosts: localhost
  tasks: [generate agent key, update direnv]

# Play 2: Remote bootstrap
- hosts: bootstrap
  remote_user: root
  tasks: [create user, configure sudo, disable root]

# Play 3: Local update
- hosts: localhost
  tasks: [update known_hosts, update SSH config]
```

### Two-Inventory Strategy

**Bootstrap inventory (linode_install/inventory.yml):**
```yaml
all:
  children:
    bootstrap:
      hosts:
        linode-ip:
      vars:
        ansible_user: root
        ansible_ssh_private_key_file: "{{ lookup('env', 'HOME') }}/.ssh/linode-root-ed25519"
```

**Production inventory (inventory/inventories.yml):**
```yaml
all:
  children:
    webservers:
      hosts:
        linode-agent:
          ansible_host: linode-ip
      vars:
        ansible_user: truck
```

## Common Patterns

### delegate_to with become

**Problem:** Play-level `become: true` affects delegated tasks

**Solution:** Use `become: no` on delegated tasks OR use separate plays
```yaml
# Pattern 1: Explicit become: no
- name: Local task
  ...
  delegate_to: localhost
  become: no

# Pattern 2: Separate play (cleaner)
- hosts: localhost
  connection: local
  tasks:
    - name: Local task
      ...
```

### Group-Based Permissions (Ubuntu)

**Use the `sudo` group (Ubuntu standard):**
```yaml
- name: Create user
  ansible.builtin.user:
    name: "{{ new_user }}"
    groups: sudo
    append: yes

- name: Configure passwordless sudo for sudo group
  ansible.builtin.lineinfile:
    path: /etc/sudoers.d/sudo-group-nopasswd
    line: "%sudo ALL=(ALL) NOPASSWD:ALL"
    create: true
    mode: '0440'
    validate: /usr/sbin/visudo -cf %s
```

**Note:** RedHat/CentOS uses `wheel` group instead

### Adding User to Docker Group

**Must happen AFTER Docker is installed:**
```yaml
# In docker installation role/playbook
- name: Install Docker
  ...

- name: Add user to docker group
  ansible.builtin.user:
    name: "{{ ansible_user }}"
    groups: docker
    append: yes  # CRITICAL: Don't remove from other groups!
```

### Path Expansion

**Problem:** Tilde doesn't expand in Ansible strings

**Solution:** Use `lookup('env', 'HOME')`
```yaml
# Wrong
path: ~/.ssh/known_hosts

# Right
path: "{{ lookup('env', 'HOME') }}/.ssh/known_hosts"
```

### File Lookups

**Read file content:**
```yaml
key: "{{ lookup('file', ssh_key_path + '.pub') }}"
```

**Read environment variable:**
```yaml
home: "{{ lookup('env', 'HOME') }}"
ssh_auth_sock: "{{ lookup('env', 'SSH_AUTH_SOCK') }}"
```

## Best Practices

### Ansible Linting
- Use FQCN (Fully Qualified Collection Names): `ansible.builtin.command`
- Avoid bare variable names in `command` and `shell`
- Always set `changed_when` for commands that don't change state
- Use `creates` argument with `command` when generating files

### Security
- Use `no_log: true` for tasks handling secrets
- Validate sudoers files: `validate: /usr/sbin/visudo -cf %s`
- Use proper file permissions: `mode: '0440'` for sudoers
- Rotate keys regularly
- Use separate keys for bootstrap vs daily use

### Organization
- Use `vars_files` for reusable variables
- Keep secrets separate (secrets.yml)
- Use `group_vars/` for group-specific configuration
- Document decisions in project wiki, reusable patterns in tech wiki

### Task Naming
- Always provide meaningful task names
- Use sentence case: "Create user account"
- Be specific: "Install Docker" not "Install"

### Idempotency
- Use `creates` with file-generating commands
- Set `changed_when: false` for read-only commands
- Check state before making changes

## Troubleshooting

### Connection Issues
```bash
# Test connection
ansible -i inventory.yml hostname -m ping

# Verbose output
ansible-playbook -vvv playbook.yml

# Check what SSH would use
ssh -G hostname
```

### Variable Debugging
```yaml
- name: Debug variable
  ansible.builtin.debug:
    var: variable_name

- name: Debug message
  ansible.builtin.debug:
    msg: "Value is {{ variable_name }}"
```

### Common Errors

**"Timeout waiting for privilege escalation prompt"**
- Check sudo configuration
- Verify user is in sudo/wheel group
- Try `become_method: sudo`

**"Failed to connect to host"**
- Check inventory IP/hostname
- Verify SSH key permissions (0600 for private key)
- Test manual SSH connection first

**"Module not found"**
- Use FQCN: `ansible.builtin.command`
- Check collection is installed: `ansible-galaxy collection list`

**"Permission denied"**
- Check file permissions
- Verify user has necessary privileges
- Use `become: yes` if needed

## Quick Reference

### Test Playbook Syntax
```bash
ansible-playbook --syntax-check playbook.yml
```

### Dry Run (Check Mode)
```bash
ansible-playbook --check playbook.yml
```

### Run Specific Tags
```bash
ansible-playbook --tags "bootstrap,config" playbook.yml
```

### Limit to Specific Hosts
```bash
ansible-playbook --limit webservers playbook.yml
ansible-playbook --limit server1 playbook.yml
```

### Extra Variables
```bash
ansible-playbook -e "ansible_user=root" playbook.yml
```

### List Hosts
```bash
ansible-inventory -i inventory.yml --list
ansible-inventory -i inventory.yml --graph
```

---

**Last Updated:** October 26, 2025  
**Maintained by:** Travis