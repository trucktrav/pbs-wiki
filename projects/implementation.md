# Implementation Log

### 2025-10-18/19: Service Deployment
**What:** Deployed Redis, Portainer, Uptime Kuma, PBS-API  
**Why:** Improve WordPress performance, better container management, uptime monitoring  
**How:** Docker compose + Traefik routing (see [Docker Wiki](../../tech/docker.md#traefik-patterns))

## 2025-10-26: Linode Bootstrap v2
**What Changed:** Three-playbook structure
**Why:** Separation of concerns, better error handling
**Result:** 5 min bootstrap time
**Gotchas:** Must use separate plays for localhost

## 2025-10-20: Redis Deployment
**What Changed:** Added Redis caching
**Why:** WordPress performance
**Result:** 40% faster page loads
**Config:** [link to actual config]