# Plant Based Southerner - Tech Wiki

## Stack Overview
**Hosting:** Linode  
**Containerization:** Docker + docker-compose.yml  
**Reverse Proxy:** Traefik (SSL/routing)  
**CMS:** WordPress  
**Page Builder:** Elementor  

## Infrastructure
- See [Linode Wiki](../../tech/linode.md) for server setup
- See [Docker Wiki](../../tech/docker.md) for service stack
- See [Ansible Wiki](../../tech/ansible.md) for deployment

## Tech Stack
- WordPress + Elementor
- Traefik reverse proxy
- Custom PBS-API

## Decisions & Solutions
- [Date]: Chose Linode over AWS because...
- [Date]: Traefik routing configuration for...

## Active Plugins
- WP Recipe Maker
- Astra (theme)
- Yoast SEO
- MailerLite
- Jetpack
- Akismet
- Essential Blocks
- Redirection
- WPZOOM
- Ultimate Member
- WPCode Lite

## Additional Services
- **Redis:** WordPress caching layer (7.4-alpine)
- **Portainer:** Container management UI
- **Uptime Kuma:** Service monitoring
- **PBS-API:** Custom Flask API for recipe matching (ManyChat integration)

## Integrations
- **Email Marketing:** MailerLite (capture & campaigns)
- **Email Provider:** Google Workspace (plantbasedsoutherner.com)
- **Automation (Planned):** n8n for self-hosted workflows

## Architecture Decisions

### 2025-10-18/19: Service Deployment
**What:** Deployed Redis, Portainer, Uptime Kuma, PBS-API  
**Why:** Improve WordPress performance, better container management, uptime monitoring  
**How:** Docker compose + Traefik routing (see [Docker Wiki](../../tech/docker.md#traefik-patterns))

**IP Allocation:**
- Redis: 192.168.1.59
- Portainer: 192.168.1.60
- Uptime Kuma: 192.168.1.61
- PBS-API: 192.168.1.62

### Testing Strategy
- Local test domain: `pbs-test.local`
- Test server: 192.168.1.106 (Proxmox)
- Pattern: Test locally → Deploy to staging → Deploy to production
- See [Homelab Wiki](../../tech/homelab.md#testing-environment) for setup

## Quick Links
- [Traefik Troubleshooting](../../tech/docker.md#troubleshooting)
- [Docker Commands](../../tech/docker.md#quick-reference-commands)
- [Homelab Testing Setup](../../tech/homelab.md#testing-environment-setup)

## Future Plans
- n8n automation setup
- Performance optimization
- ~~Backup strategies~~ ✅ Implemented (daily automated DB backups)
- Move from staging to production Let's Encrypt certificates

---

**Last Updated:** October 26, 2025  
**Maintained by:** Travis with Claude