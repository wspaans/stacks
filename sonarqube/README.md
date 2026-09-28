# Update instructions for Sonarqube (Docker)

## Overview

When upgrading SonarQube in Docker, the application will enter **maintenance mode** during the upgrade process. This is **normal and expected behavior** - it indicates that the database schema needs to be migrated to match the new version. Do NOT restore from backup immediately; follow these steps instead.

## Prerequisites

- Ensure your database disk usage is **below 50%** before starting (migrations may duplicate tables temporarily)
- Check [Release Upgrade Notes](https://docs.sonarsource.com/sonarqube-server/latest/server-upgrade-and-maintenance/upgrade/release-upgrade-notes/) for version-specific requirements
- Verify [Plugin Version Matrix](https://docs.sonarsource.com/sonarqube/latest/setup-and-upgrade/plugin-version-matrix/) if using third-party plugins
- Have a **database backup** before starting (safety measure)

## Upgrade Procedure

### 1. Check current version

```bash
# Check your current SonarQube version
docker exec sonarqube cat /opt/sonarqube/version.txt

# Or check the image tag
docker inspect sonarqube --format='{{.Config.Image}}'
```

### 2. Stop and remove the SonarQube container

```bash
# Stop the running container
docker stop sonarqube

# Remove the container (keeps volumes intact)
docker rm sonarqube

# IMPORTANT: Do NOT remove volumes or use -v flag with docker-compose down
# Do NOT run docker system prune or docker volume prune
```

For docker-compose:

```bash
# Stop the services
docker-compose down

# Do NOT use -v flag (that would delete volumes with your data)
```

### 3. Pull the new SonarQube image

```bash
# Pull the specific version you want to upgrade to
docker pull sonarqube:community  # for latest community edition
# OR for a specific version:
docker pull sonarqube:10.8-community
```

### 4. Start the new container

```bash
# Using docker-compose (recommended):
docker-compose up -d

# Or manually with docker:
docker run -d --name sonarqube \
  -p 9000:9000 \
  -e SONAR_JDBC_URL=jdbc:postgresql://db:5432/sonar \
  -e SONAR_JDBC_USERNAME=sonar \
  -e SONAR_JDBC_PASSWORD=kaaskroket \
  -v sonarqube_data:/opt/sonarqube/data \
  -v sonarqube_extensions:/opt/sonarqube/extensions \
  -v sonarqube_logs:/opt/sonarqube/logs \
  sonarqube:community
```

**Important:** Use the **same volume names** as your previous container to preserve your data.

### 5. Complete database migration (THIS IS THE CRITICAL STEP)

After starting the new container, SonarQube will be in **maintenance mode**. This is normal.

1. Open your browser and navigate to:

   ``` text
   http://<your-server>:9000/setup

   ```

   If you have a custom context path (e.g., `/sonar`), use:

   ``` text
   http://<your-server>:9000/sonar/setup
   ```

2. The setup page will show a **database migration** screen

3. Click the **Upgrade** button to start the migration

4. Wait for the migration to complete (this may take several minutes for large databases)

5. SonarQube will automatically restart and exit maintenance mode

**If the migration fails:** Check the container logs:

```bash
docker logs sonarqube
```

### 6. Verify the upgrade

```bash
# Check the new version
docker exec sonarqube cat /opt/sonarqube/version.txt

# Access the web interface at http://<your-server>:9000
```

## Troubleshooting Maintenance Mode

### "Database needs to be migrated" message

This is the **expected behavior**. You MUST visit the `/setup` page to complete the migration.

### Stuck in maintenance mode after accessing /setup

1. Check the migration status in the logs:

   ```bash
   docker logs sonarqube
   ```

2. Look for errors like:
   - Database connection issues
   - Plugin incompatibility
   - Disk space issues
3. If the migration failed, fix the issue and restart the container

### If you restored from backup and want to try again

1. Stop the container: `docker stop sonarqube`
2. Remove the container: `docker rm sonarqube`
3. Ensure your database is restored to the pre-upgrade state
4. Start the **old version** container to verify it works
5. Then attempt the upgrade again

## Rollback Procedure

If the upgrade fails and you need to revert:

```bash
# Stop the new container
docker stop sonarqube
docker rm sonarqube

# Start the old version with the same volumes
docker run -d --name sonarqube \
  -p 9000:9000 \
  -e SONAR_JDBC_URL=jdbc:postgresql://db:5432/sonar \
  -e SONAR_JDBC_USERNAME=sonar \
  -e SONAR_JDBC_PASSWORD=kaaskroket \
  -v sonarqube_data:/opt/sonarqube/data \
  -v sonarqube_extensions:/opt/sonarqube/extensions \
  -v sonarqube_logs:/opt/sonarqube/logs \
  sonarqube:<old-version>-community
```

**Note:** If you already ran the database migration, you may need to restore your database from backup before rolling back.

## Important Warnings

- ❌ **Never** use `docker-compose down -v` - this deletes your data volumes
- ❌ **Never** run `docker system prune` or `docker volume prune` - this deletes your database
- ❌ **Never** use `:latest` tag in production - always pin to a specific version
- ✅ **Always** backup your database before upgrading
- ✅ **Always** check plugin compatibility
- ✅ **Always** verify database disk space is < 50%

## Version-Specific Notes

- Upgrading from **8.9.x LTS to 9.9.x LTS**: The `:lts` Docker tag is replaced with every new LTA release. Use explicit version tags.
- Upgrading from **7.x to 8.x+**: Major changes require careful planning. Review the upgrade guide for your target version.
- PostgreSQL version: Ensure your PostgreSQL version is compatible with the SonarQube version you're upgrading to.

## Additional Resources

- [Official SonarQube Upgrade Documentation](https://docs.sonarsource.com/sonarqube-server/latest/server-upgrade-and-maintenance/upgrade/upgrade/)
- [Docker Image Documentation](https://hub.docker.com/_/sonarqube)
- [Plugin Version Matrix](https://docs.sonarsource.com/sonarqube/latest/setup-and-upgrade/plugin-version-matrix/)
- [Release Upgrade Notes](https://docs.sonarsource.com/sonarqube-server/latest/server-upgrade-and-maintenance/upgrade/release-upgrade-notes/)
