# Homelab

This repo contains all the docker compose files for my homelab.

## Update Strategy (Configured 2026-09-28)

### Overview
This repository uses **Renovate** for dependency updates and **Gitea Actions** for automated deployments. All Docker images are now pinned to specific versions to enable reliable updates via Renovate PRs.

### Update Classification

| Service | Update Type | Deployment | Notes |
|---------|-------------|------------|-------|
| **sonarqube** | Manual | Manual approval required | Security-critical, requires manual testing |
| **jenkins** | Manual | Manual approval required | CI/CD system, requires manual testing |
| **gitea** | Manual | Manual approval required | Version control system, requires manual testing |
| **gitea-runner** | Manual | Manual approval required | Runner for Gitea Actions, requires manual testing |
| **immich** | Semi-auto | Auto for minor/patch, manual for major | Major versions require manual approval |
| **All others** | Auto | Auto-deploy via Gitea Actions | firefly, nextcloud, nginx-proxy-manager, nightscout, omada, renovate, etc. |

### Docker Image Pinning
All Docker images have been pinned to specific versions:
- Replaced all `:latest` tags with specific versions
- Used SHA256 hashes where appropriate (e.g., immich dependencies)
- Custom built images (e.g., nextcloud-smb) remain as-is

### How It Works

1. **Renovate** monitors this repository and creates PRs when new versions are available
2. **Gitea Actions** workflow (`.gitea/workflows/pipeline.yaml`) triggers on push to main
3. The workflow:
   - Detects which docker-compose files were changed
   - For services marked as manual (sonarqube, jenkins, gitea, gitea-runner): outputs a warning and skips auto-deploy
   - For immich: checks if it's a major version change (requires manual) or minor/patch (auto-deploys)
   - For all other services: automatically deploys via SSH to the Proxmox LXC

### Manual Deployment

For services requiring manual deployment, you can run:
```bash
cd /path/to/stacks/<service-name>
docker compose pull
docker compose up -d
```

### Prerequisites for Auto-Deployment

To enable auto-deployment, you need to configure the following Gitea secrets:
- `SSH_PRIVATE_KEY`: SSH private key with access to the Proxmox LXC
- `SSH_HOST`: IP or hostname of the Proxmox LXC
- `SSH_USER`: SSH username (e.g., root)

### Renovate Configuration

Renovate presets are configured in `renovate-config/shared-presets.json`:
- Manual approval for: sonarqube, jenkins, gitea, gitea-runner
- Major version manual approval for: immich
- Auto-merge for all other services

### Backup Strategy

All LXCs on Proxmox have backups that can be restored if deployments fail. This allows safe auto-deployment for most services.

---

## Service Inventory as per 2026-09-28

| Number | Type | ServiceName    | InstallType    | updateType                   | last updated          |
|--------|------|----------------|----------------|------------------------------|-----------------------|
| N/A    | host | proxmox        | native         | apt-get                      | 2026-09-17            |
| 102    | lxc  | autotune       | docker compose | ci/cd gitea actions          | N/A                   |
| 104    | vm   | home-assistant | native/HAOS    | web                          | 2026-09-23            |
| 105    | vm   | nightscout     | docker-compose | docker compose pull + apt-get| 2026-09-20            |
| 106    | vm   | nginx-proxy    | docker-compose | docker-compose pull + up -d  | 2026-09-17            |
| 110    | lxc  | adguard        | native         | web                          | 2026-09-17            |
| 111    | lxc  | adguard        | native         | web                          | 2026-09-17            |
| 112    | lxc  | tailscale      | native         | apt-get                      | 2026-09-22            |
| 113    | lxc  | beszel+kuma    | native         | apt-get                      | 2026-09-17            |
| 114    | lxc  | omada          | docker-compose | docker-compose pull + up -d  | 2026-09-17            |
| 115    | lxc  | samba          | native         | unattended-upgrades          | daily from 2026-09-26 |
| 116    | lxc  | immich         | docker compose | docker-compose pull + up -d  | 2026-09-22            |
| 117    | lxc  | firefly        | docker compose | docker-compose pull + up -d  | 2026-09-28            |
| 118    | lxc  | mail           | native         | unattended-upgrades          | daily from 2026-09-26 |
| 119    | lxc  | nextcloud      | docker compose | docker pull                  | never                 |
| 120    | lxc  | glucose-app    | docker compose | ci/cd gitea actions          | N/A                   |
| 121    | lxc  | gitea+runner   | docker compose | docker compose pull + up -d  | Never                 |
| 122    | lxc  | sonarqube      | docker compose | docker-compose pull + up -d  | 2026-09-22            |
| 123    | lxc  | jenkins        | docker compose | ci/cd gitea actions          | N/A                   |
