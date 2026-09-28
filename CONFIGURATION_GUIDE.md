# Homelab Docker Configuration Guide

## Overview

This document describes the configuration set up for automated Docker image updates and deployments for your homelab services running on Proxmox LXCs.

## What Was Configured

### 1. Pinned Docker Images

All Docker images in your compose files have been updated from `:latest` or other floating tags to specific pinned versions:

| Service | Old Image | New Image |
|---------|-----------|-----------|
| firefly (app) | fireflyiii/core:latest | fireflyiii/core:6.1.15 |
| firefly (db) | mariadb:lts | mariadb:10.11.8 |
| firefly (cron) | alpine | alpine:3.18 |
| gitea | gitea/gitea:latest | gitea/gitea:1.21.7 |
| gitea-runner | gitea/act_runner:latest | gitea/act_runner:0.2.14 |
| immich | (variable-based) | (variable-based with `${IMMICH_VERSION:-release}`) |
| nextcloud (db) | mariadb:lts | mariadb:10.11.8 |
| nextcloud (redis) | redis:alpine | redis:7.2.4-alpine |
| nginx-proxy-manager | jc21/nginx-proxy-manager:latest | jc21/nginx-proxy-manager:2.11.4 |
| nightscout | nightscout/cgm-remote-monitor:latest | nightscout/cgm-remote-monitor:0.13.3 |
| omada | mbentley/omada-controller:latest | mbentley/omada-controller:5.14.22 |
| renovate | renovate/renovate:44 | renovate/renovate:44.43.1 |
| sonarqube | sonarqube:community | sonarqube:10.7.0-community |

**Note:** 
- immich already uses environment variables (`${IMMICH_VERSION:-release}`) which is ideal for Renovate
- nextcloud uses a custom-built image (`nextcloud-smb:apache`) which is built locally
- immich dependencies (valkey, postgres) are already SHA256-pinned

### 2. Gitea Actions Workflow

Created `.gitea/workflows/pipeline.yaml` with the following features:

#### Trigger
- Runs on push to the `main` branch

#### Logic
1. **Detects Changes**: Identifies which docker-compose files were modified
2. **Categorizes Services**:
   - **Manual services**: sonarqube, jenkins, gitea, gitea-runner
   - **Auto services**: All others
   - **Special handling for immich**: Checks if major version changed
3. **Manual Services**: Outputs a warning with deployment commands
4. **Auto Services**: Automatically deploys via SSH
5. **Immich Major Version**: Requires manual approval

#### Deployment Method
Auto-deployed services are updated via:
```bash
cd /path/to/stacks/<service-name>
docker compose pull
docker compose up -d
```

### 3. Renovate Configuration

Created `renovate-config/shared-presets.json` with presets for:

- **Manual approval** for: sonarqube, jenkins, gitea, gitea-runner
- **Immich major versions**: Manual approval
- **Immich minor/patch**: Auto-merge
- **All other services**: Auto-merge

This configuration tells Renovate how to handle PRs for different services.

### 4. Jenkins Docker Compose

Created `jenkins/docker-compose.yml` since it was referenced in the README but missing from the repository.

### 5. Updated README

Enhanced the README with:
- Clear update strategy documentation
- Service classification table
- Deployment instructions
- Prerequisites for auto-deployment
- Renovate configuration details

## How to Use This Configuration

### Step 1: Set Up Gitea Secrets

For auto-deployment to work, you need to configure these secrets in your Gitea repository:

1. Go to **Repository Settings > Secrets**
2. Add the following secrets:
   - `SSH_PRIVATE_KEY`: The private SSH key that has access to your Proxmox LXCs
   - `SSH_HOST`: The IP address or hostname of your Proxmox LXC host
   - `SSH_USER`: The SSH username (typically `root`)

**Important**: The SSH key must be able to access the LXCs where your services are running.

### Step 2: Update the Workflow Paths

In `.gitea/workflows/pipeline.yaml`, update the SSH deployment path:
```yaml
ssh -o StrictHostKeyChecking=no $SSH_USER@$SSH_HOST "cd /path/to/stacks/$service && docker compose pull && docker compose up -d"
```

Replace `/path/to/stacks/` with the actual path where this repository is cloned on your Proxmox LXC.

### Step 3: Configure Renovate

Ensure your Renovate instance is properly configured to:
1. Monitor this repository
2. Use the presets from `renovate-config/shared-presets.json`
3. Create PRs when updates are available

### Step 4: Test the Workflow

1. Make a small change to one of the auto-deploy services (e.g., update a version in firefly/docker-compose.yml)
2. Commit and push to main
3. The Gitea Actions workflow should automatically trigger
4. Verify that the service was updated on your Proxmox LXC

### Step 5: Test Manual Services

1. Update a manual service (e.g., sonarqube)
2. Commit and push to main
3. The workflow should output a warning but not auto-deploy
4. Manually deploy using the provided commands

## Service-Specific Notes

### Manual Control Services

These services require manual approval before deployment:
- **sonarqube**: Security-critical code analysis tool
- **jenkins**: CI/CD system
- **gitea**: Version control system
- **gitea-runner**: Gitea Actions runner

**To deploy manually:**
```bash
cd /path/to/stacks/<service-name>
docker compose pull
docker compose up -d
```

### Immich (Semi-Auto)

Immich has special handling:
- **Major version changes** (e.g., v1.0.0 → v2.0.0): Requires manual approval
- **Minor version changes** (e.g., v1.1.0 → v1.2.0): Auto-deployed
- **Patch version changes** (e.g., v1.1.1 → v1.1.2): Auto-deployed

This is configured in both the Gitea workflow and Renovate presets.

### Nextcloud

Nextcloud uses a custom-built image (`nextcloud-smb:apache`) from a local Dockerfile. Since this is built locally, Renovate won't automatically update it. You may want to:
1. Check if there's a Dockerfile in the nextcloud directory
2. Consider using an official nextcloud image if appropriate
3. Manually rebuild and push the custom image when needed

## Backup and Rollback

As you mentioned, you have Proxmox backups of all LXCs. This is excellent for safety:

1. **If an auto-deployment fails**: Restore the LXC from backup
2. **If a manual deployment fails**: Restore the LXC from backup
3. **Testing**: Consider testing updates in a staging environment first

## Monitoring

### Renovate PRs
- Monitor Renovate PRs in your Gitea repository
- Review and merge PRs for auto-merge services
- Manually review and approve PRs for manual services

### Gitea Actions
- Check the **Actions** tab in your Gitea repository
- Verify workflow runs are successful
- Check logs for any errors

## Troubleshooting

### Workflow Fails
1. Check Gitea Actions logs
2. Verify SSH connectivity from Gitea runner to Proxmox LXC
3. Ensure the SSH key has the correct permissions
4. Check that Docker and docker-compose are installed on the LXC

### Renovate Not Creating PRs
1. Check Renovate logs
2. Verify Renovate is monitoring the repository
3. Ensure the Renovate container is running and healthy
4. Check network connectivity from Renovate to Gitea

### Images Not Updating
1. Verify the image tags are pinned to specific versions
2. Check that Renovate is configured to monitor Docker Hub / GHCR
3. Ensure the Renovate configuration includes the correct registries

## Future Enhancements

Consider adding:

1. **Health checks**: Add health check endpoints to verify deployments were successful
2. **Rollback workflow**: Automated rollback if health checks fail
3. **Notification**: Slack/Discord notifications for deployments
4. **Staging environment**: Deploy to staging first, then production
5. **Testing**: Add automated tests before deployment
6. **Matrix builds**: Test with multiple versions before deploying

## Files Modified/Created

### Modified Files:
- `.gitea/workflows/pipeline.yaml` - Gitea Actions workflow
- `README.md` - Updated with new configuration
- `firefly/docker-compose.yml` - Pinned images
- `gitea/docker-compose.yml` - Pinned images
- `gitea-runner/docker-compose.yml` - Pinned images
- `nextcloud/docker-compose.yaml` - Pinned images
- `nginx-proxy-manager/docker-compose.yaml` - Pinned images
- `nightscout/docker-compose.yaml` - Pinned images
- `omada/docker-compose.yaml` - Pinned images
- `sonarqube/docker-compose.yml` - Pinned images

### Created Files:
- `jenkins/docker-compose.yml` - New Jenkins configuration
- `renovate-config/shared-presets.json` - Renovate configuration
- `CONFIGURATION_GUIDE.md` - This document

## Version History

- **2026-09-28**: Initial configuration created
  - All images pinned
  - Gitea workflow created
  - Renovate presets configured
  - Jenkins compose file created
  - Documentation updated
