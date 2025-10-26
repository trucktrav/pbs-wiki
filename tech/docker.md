# Docker & Containerization Wiki

## Traefik Reverse Proxy

### Key Concepts
- **SSL Termination:** Traefik handles HTTPS (443), talks to containers via HTTP (80) internally
- **Label System:** `traefik.http.*` labels work for both HTTP and HTTPS traffic
- **Network Management:** `traefik.docker.network` label required when containers are on multiple networks
- **Port Exposure:** Only Traefik needs exposed ports; other containers use internal Docker networks
- **Entrypoints:** HTTP entrypoint = `web`, HTTPS entrypoint = `websecure`

### Common Services Stack
Typical deployment includes:
- Traefik (reverse proxy + SSL)
- Redis (caching layer)
- Portainer (container management UI)
- Application containers (WordPress, custom APIs, etc.)
- Monitoring (Uptime Kuma, etc.)

### Quick Reference Commands

**Check all containers:**
```bash
docker ps --format "table {{.Names}}\t{{.Status}}"
```

**View Traefik routing:**
```bash
docker logs traefik 2>&1 | grep -i "Creating router"
docker exec traefik wget -qO- http://localhost:8080/api/http/routers
```

**Test container connectivity:**
```bash
curl -H "Host: domain.local" http://localhost:80
```

**Nuclear option (fresh start):**
```bash
docker stop $(docker ps -q)
docker rm $(docker ps -aq)
docker network prune -f
# Then redeploy via Ansible
```

**Check what's listening on ports:**
```bash
sudo netstat -tlnp | grep :80
sudo ss -tlnp | grep :443
```

### Troubleshooting

**Traefik 404 Errors:**
- Check container has proper labels: `docker inspect <container> | grep -A 10 Labels`
- Verify networks exist: `docker network ls`
- Check Traefik logs for router creation: `docker logs traefik | grep <service>`
- Nuclear option: Stop all containers, prune networks, redeploy

**Nothing Listening on Ports 80/443:**
- Verify Traefik ports section exists in compose.yml
- Check port mappings: `docker ps | grep traefik`
- Ensure networks were created before Traefik started
- If UFW enabled: `sudo ufw allow 80/tcp && sudo ufw allow 443/tcp`

**Container Can't Connect:**
- Multi-network containers need `traefik.docker.network` label
- Verify container networks: `docker inspect <container> | grep -A 5 Networks`
- Test internal connectivity: `docker exec traefik ping <container-name>`

**Browser Issues:**
- Hard refresh to clear cache: `Ctrl+Shift+R` (Windows/Linux) or `Cmd+Shift+R` (Mac)
- For local testing, verify `/etc/hosts` file has correct entries
- SSL warnings expected with Let's Encrypt staging certificates

### Best Practices
- Use internal Docker networks for container communication
- Only expose Traefik ports to host
- Label all containers for Traefik routing
- Use staging Let's Encrypt certificates for testing
- Keep Traefik configuration in version control