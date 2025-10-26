# Linode Wiki

## Production Hosting

### Deployment Pattern
- Use Ansible for consistent deployments
- Docker + docker-compose for service orchestration
- Traefik for reverse proxy + SSL

### Environment Separation
- **Production:** `plantbasedsoutherner.com` (Linode)
- **Staging:** Homelab environment for testing
- **Testing:** Local development with `.local` domains

### Best Practices
- Test in staging before production deploy
- Use Ansible for both staging and production (same playbooks)
- Keep staging environment identical to production