# SSH Keys & Security Wiki

## Key Management Strategies

### Bootstrap vs Daily-Use Keys

**Two-key strategy for server management:**

**Bootstrap Key (Temporary Access):**
- **Purpose:** Initial server setup only
- **Name:** `linode-root-ed25519`
- **User:** root
- **Lifecycle:** Used once per server, then root access disabled
- **Location:** `~/.ssh/linode-root-ed25519`

**Agent Key (Daily Operations):**
- **Purpose:** Daily operations as regular user
- **Name:** `linode-agent-ed25519` (or server-specific)
- **User:** Regular user (truck, etc.)
- **Lifecycle:** Used for all normal operations
- **Location:** `~/.ssh/linode-agent-ed25519`

### Key Generation

**Standard pattern:**
```bash
ssh-keygen -t ed25519 \
  -f ~/.ssh/key-name \
  -C "description or email" \
  -N "passphrase"
```

**In Ansible:**
```yaml
- name: Generate SSH key
  ansible.builtin.command: >
    ssh-keygen -t ed25519
    -f {{ key_path }}
    -C "{{ description }}"
    -N "{{ passphrase }}"
  args:
    creates: "{{ key_path }}"
```

**Always use passphrases!**

### Key Types

**Recommended: ed25519**
- Smaller keys
- Better performance
- Modern cryptography

**Alternative: RSA 4096**
- Wider compatibility
- Larger keys
- Older but well-tested

## SSH Config Management

### Basic Pattern
```
Host nickname
    HostName linode-ip
    User username
    IdentityFile ~/.ssh/key-name
```

### Advanced Options
```
Host linode-agent
    HostName linode-ip
    User truck
    IdentityFile ~/.ssh/linode-agent-ed25519
    Port 22
    StrictHostKeyChecking accept-new
    HostKeyAlias linode-agent  # For known_hosts management
```

### Automation with Ansible
```yaml
- name: Add SSH config entry
  ansible.builtin.blockinfile:
    path: "{{ lookup('env', 'HOME') }}/.ssh/config"
    create: true
    mode: '0600'
    marker: "# {mark} ANSIBLE MANAGED - {{ project_name }}"
    block: |
      Host {{ nickname }}
        HostName {{ ip_address }}
        User {{ username }}
        IdentityFile {{ key_path }}
```

### HostKeyAlias Use Case

**When you have multiple services on one IP:**
```
# Service 1
Host service1
    HostName linode-ip
    Port 22
    HostKeyAlias service1

# Service 2
Host service2
    HostName linode-ip
    Port 2222
    HostKeyAlias service2
```

Now `known_hosts` stores them separately:
```
service1 ssh-ed25519 AAAA...
service2 ssh-ed25519 BBBB...
```

Can remove one without affecting the other!

## SSH Agent Management

### direnv Integration (Project-Scoped)

**Best for:** Project-specific keys, temporary loading

**Setup:**
```bash
# Install
sudo apt install direnv

# Add to shell
echo 'eval "$(direnv hook bash)"' >> ~/.bashrc
echo 'eval "$(direnv hook zsh)"' >> ~/.zshrc
```

**Create .envrc:**
```bash
echo "🔑 Loading project SSH key..."
ssh-add ~/.ssh/project-key
```

**Allow directory:**
```bash
direnv allow
```

**Workflow:**
1. `cd` into project → prompts for passphrase → key loaded
2. Close terminal → key removed automatically
3. Scoped to just that project!

**Automation with Ansible:**
```yaml
- name: Create/update .envrc
  ansible.builtin.copy:
    dest: "{{ project_root }}/.envrc"
    content: |
      echo "🔑 Loading {{ key_description }}..."
      ssh-add {{ key_path }}
    mode: '0600'

- name: Allow direnv
  ansible.builtin.command:
    cmd: direnv allow {{ project_root }}
```

### keychain (Session-Wide)

**Best for:** Keys you use across multiple projects

**Setup:**
```bash
sudo apt install keychain

# Add to ~/.bashrc or ~/.zshrc
eval $(keychain --eval --agents ssh id_ed25519 linode-key)
```

**Workflow:**
1. First terminal → prompts for passphrase
2. Subsequent terminals → uses cached key
3. Reboot → prompts again

### Comparison: direnv vs keychain

**direnv:**
- ✅ Project-scoped
- ✅ Auto-removed when leaving directory
- ✅ Better security (limited scope)
- ❌ Re-prompts per project

**keychain:**
- ✅ Session-wide
- ✅ One passphrase per boot
- ✅ Convenient for many projects
- ❌ Broader access

**Recommendation:** Use direnv for bootstrap keys, keychain for daily keys

## known_hosts Management

### Manual Commands
```bash
# Add a host key
ssh-keyscan hostname >> ~/.ssh/known_hosts

# Remove a host key
ssh-keygen -R hostname

# Remove by IP
ssh-keygen -R linode-ip

# Check if host is in known_hosts
ssh-keygen -F hostname
```

### Hashed Entries
```bash
# Scan with hashing (-H flag)
ssh-keyscan -H hostname >> ~/.ssh/known_hosts
```

**Hashed format:**
```
|1|base64data= ssh-ed25519 AAAA...
```

**Benefits:**
- Hides which hosts you connect to
- Better privacy

**Drawbacks:**
- Harder to manually manage
- Can't grep for specific hosts

### Ansible Management
```yaml
- name: Scan host key
  ansible.builtin.command: ssh-keyscan {{ hostname }}
  register: host_key

- name: Remove old key
  ansible.builtin.known_hosts:
    path: "{{ lookup('env', 'HOME') }}/.ssh/known_hosts"
    name: "{{ hostname }}"
    state: absent

- name: Add new key
  ansible.builtin.known_hosts:
    path: "{{ lookup('env', 'HOME') }}/.ssh/known_hosts"
    name: "{{ hostname }}"
    key: "{{ host_key.stdout }}"
    state: present
```

### Multiple Hosts, Same IP

**Problem:** Removing by IP removes all entries

**Solution 1: Use HostKeyAlias** (see SSH Config section)

**Solution 2: Different ports**
```
[linode-ip]:22 ssh-ed25519 AAAA...
[linode-ip]:2222 ssh-ed25519 BBBB...
```

**Solution 3: Don't remove, just update**
```yaml
- name: Update host key (replaces)
  ansible.builtin.known_hosts:
    name: "{{ hostname }}"
    key: "{{ new_key }}"
    state: present  # Overwrites existing
```

## Security Best Practices

### Key Security

✅ Always use passphrases  
✅ Use ed25519 algorithm  
✅ Proper file permissions:
  - Private key: `0600` (read/write owner only)
  - Public key: `0644` (readable by all)
  - SSH directory: `0700`
  - SSH config: `0600`
```bash
# Fix permissions
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
chmod 600 ~/.ssh/config
```

### Key Rotation

**Regular rotation schedule:**
- Bootstrap keys: Per-project (disposable)
- Daily keys: Every 6-12 months
- Compromised keys: Immediately

**Rotation process:**
1. Generate new key
2. Add new key to authorized_keys
3. Test new key works
4. Remove old key from authorized_keys
5. Delete old private key

### SSH Hardening

**Server-side (/etc/ssh/sshd_config):**
```
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys
X11Forwarding no
```

**Restart after changes:**
```bash
sudo systemctl restart sshd  # Ubuntu
sudo systemctl restart ssh   # Debian
```

### authorized_keys Management

**Add key:**
```bash
cat ~/.ssh/key.pub >> ~/.ssh/authorized_keys
```

**Ansible:**
```yaml
- name: Add SSH key
  ansible.posix.authorized_key:
    user: "{{ username }}"
    key: "{{ lookup('file', key_path + '.pub') }}"
```

**Remove key:**
```bash
# Edit file and remove the line
nano ~/.ssh/authorized_keys
```

**Proper permissions:**
```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

## Troubleshooting

### Permission Errors

**Symptoms:**
```
Permission denied (publickey)
```

**Check:**
```bash
# Private key
ls -la ~/.ssh/id_ed25519
# Should be: -rw------- (0600)

# SSH directory
ls -lad ~/.ssh
# Should be: drwx------ (0700)

# Fix
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
```

### Agent Issues

**Check if agent is running:**
```bash
echo $SSH_AUTH_SOCK
# Should show a path like /tmp/ssh-XXX/agent.12345
```

**List keys in agent:**
```bash
ssh-add -l
```

**Add key manually:**
```bash
ssh-add ~/.ssh/key-name
```

**Remove all keys:**
```bash
ssh-add -D
```

### Connection Debugging

**Verbose SSH connection:**
```bash
ssh -v user@host    # Basic
ssh -vv user@host   # More verbose
ssh -vvv user@host  # Maximum verbosity
```

**Common issues:**
- Key not in agent: `ssh-add key-name`
- Wrong permissions: `chmod 600 key-name`
- Wrong user: Check `User` in SSH config
- Wrong key: Check `IdentityFile` in SSH config
- Host key mismatch: `ssh-keygen -R hostname`

### expect Module Issues

**Problem:** Hanging when adding key to agent in Ansible

**Causes:**
- Missing `pexpect` Python library
- Running as wrong user (root instead of local user)
- `SSH_AUTH_SOCK` not available

**Solutions:**
1. Install pexpect: `pip install pexpect`
2. Use separate play for localhost tasks
3. Use `become: no` on delegated tasks
4. Better: Use direnv instead of expect module

## Quick Reference

### Generate Key
```bash
ssh-keygen -t ed25519 -f ~/.ssh/key-name -C "description"
```

### Add to Agent
```bash
ssh-add ~/.ssh/key-name
```

### Copy to Server
```bash
ssh-copy-id -i ~/.ssh/key-name.pub user@host
```

### Test Connection
```bash
ssh -T user@host
```

### List Agent Keys
```bash
ssh-add -l
```

### Remove from known_hosts
```bash
ssh-keygen -R hostname
```

### Check Permissions
```bash
ls -la ~/.ssh/
```

---

**Last Updated:** October 26, 2025  
**Maintained by:** Travis