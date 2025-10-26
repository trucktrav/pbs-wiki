# Homelab Wiki

## Testing Environment Setup

### Local Test Domains
**Pattern:** Create local test domains to keep testing separate from production

**Example Setup:**
- Local test domain: `pbs-test.local`
- Test server IP: 192.168.1.106 (Proxmox container)
- Uses `/etc/hosts` file for DNS resolution during local testing
- Keeps testing separate from production domains

**Benefits:**
- Safe testing without affecting production
- Can use same Ansible playbooks for both
- Easy to spin up/tear down

### /etc/hosts Configuration
```bash
# Add local test domain
echo "192.168.1.106 pbs-test.local" | sudo tee -a /etc/hosts
```

### Service IP Allocation Strategy
**Pattern:** Assign static IPs to services for easy management

**Example:**
- Service 1: 192.168.1.59 (Redis)
- Service 2: 192.168.1.60 (Portainer)
- Service 3: 192.168.1.61 (Monitoring)
- Service 4: 192.168.1.62 (Custom API)

### Proxmox Container Setup
- Use containers for lightweight services
- Easy snapshots for testing
- Quick deployment via templates

## Network Architecture
- Production: Cloud hosting (Linode)
- Staging: Homelab (Proxmox)
- Testing: Local containers