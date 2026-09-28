# Samba LXC Container - Infrastructure Documentation

## Overview

This document provides comprehensive infrastructure documentation for the LXC container acting as a Samba file server for the home NAS environment. The container hosts family photos and documents which are mounted into Immich (192.168.2.63) and Nextcloud (192.168.2.55) servers respectively.

**Document Version:** 1.0  
**Last Updated:** 2026-09-26  
**Author:** Infrastructure Documentation  
**Classification:** Internal - Home Lab Infrastructure

---

## Table of Contents

1. [Infrastructure Overview](#infrastructure-overview)
2. [Container Specifications](#container-specifications)
3. [Storage Architecture](#storage-architecture)
4. [Network Configuration](#network-configuration)
5. [Samba Configuration](#samba-configuration)
6. [File System Layout](#file-system-layout)
7. [Security Configuration](#security-configuration)
8. [Monitoring and Maintenance](#monitoring-and-maintenance)
9. [Update Procedures](#update-procedures)
10. [Backup and Recovery](#backup-and-recovery)
11. [Troubleshooting](#troubleshooting)
12. [Appendices](#appendices)

---

## Infrastructure Overview

### Purpose

This LXC container provides SMB/CIFS file sharing services for the home network, serving as the central NAS storage point. The container implements a secure, performant file sharing solution with the following characteristics:

- **Primary Role:** Samba File Server
- **Secondary Roles:** None (dedicated container)
- **Data Classification:** Family photos, personal documents, home media
- **Sensitivity Level:** HIGH (contains irreplaceable family photos)

### Architecture Diagram

```text
Proxmox Host
├── ZFS Pool: zfs-pool
│   └── Dataset: zfs-pool/data/fileshare (1.5TB)
│       └── Sub-dataset: zfs-pool/data/fileshare/Fotos (2.3TB)
│
LXC Container (ID: 115, hostname: samba)
├── Mount: /srv/fileshare → zfs-pool/data/fileshare
├── Mount: /srv/fileshare/Fotos → zfs-pool/data/fileshare/Fotos
└── Service: Samba (smbd, nmbd)
    ├── Share: fileshare
    └── Share: documents

Consumers:
├── Immich Server (192.168.2.63) → mounts /srv/fileshare/Fotos
└── Nextcloud Server (192.168.2.55) → mounts /srv/fileshare (excluding Fotos)
```

---

## Container Specifications

### Basic Information

| Parameter             | Value             | Notes                                                              |
|-----------------------|-------------------|--------------------------------------------------------------------|
| **Hostname**          | samba             | FQDN: samba.local                                                  |
| **Container ID**      | 115               | Proxmox VE LXC ID (inferred from /dev/mapper/pve-vm--115--disk--0) |
| **IP Address**        | 192.168.2.66/24   | Static assignment                                                  |
| **MAC Address**       | bc:24:11:ae:43:e4 | Virtual NIC                                                        |
| **Network Interface** | eth0              | Bridged to Proxmox host                                            |
| **Default Gateway**   | 192.168.2.254     | Proxmox host or router                                             |
| **DNS Server**        | 192.168.2.53      | Local DNS                                                          |

### Operating System

| Parameter          | Value               | Notes                 |
|--------------------|---------------------|-----------------------|
| **Distribution**   | Debian GNU/Linux 12 | Code name: bookworm   |
| **Kernel**         | 7.0.14-4-pve        | Proxmox VE kernel     |
| **Architecture**   | x86_64              | AMD64                 |
| **Container Type** | LXC (Privileged)    | Running on Proxmox VE |
| **Init System**    | systemd             | Standard Debian       |

### Resource Allocation

| Resource         | Allocated       | Current Usage       | Notes                            |
|------------------|-----------------|---------------------|----------------------------------|
| **CPU**          | Host shared     | Low (0.89 load avg) | No CPU limits                    |
| **Memory**       | 1.0 GiB         | ~20 MiB used        | With 512 MiB swap                |
| **Root Disk**    | 3.9 GiB ext4    | 893 MiB used (24%)  | /dev/mapper/pve-vm--115--disk--0 |
| **Data Storage** | ZFS passthrough | 985 GB used         | See Storage Architecture         |

### Container Creation Date

- **Created:** 2026-07-09 ~19:28-19:29 UTC
- **First Boot:** 2026-07-09 19:29:50 UTC
- **Current Uptime:** 18+ days (as of 2026-09-26)
- **Last Reboot:** 2026-09-08 05:27:13 UTC

---

## Storage Architecture

### Storage Design

**Key Design Principle:** Files are NOT stored inside the LXC container. Instead, ZFS datasets from the Proxmox host are directly mounted into the container. This provides:

1. **Data Safety:** Files remain on the Proxmox host's ZFS pool with checksum protection
2. **Performance:** Direct ZFS access without container filesystem overhead
3. **Flexibility:** Container can be recreated without affecting data
4. **Snapshot Support:** ZFS snapshots are accessible for Previous Versions (shadow copy)

### ZFS Dataset Structure

```text
zfs-pool/
└── data/
    └── fileshare/          (1.5TB ZFS dataset)
        ├── [all files]     (~85GB: documents, videos, etc.)
        └── Fotos/           (2.3TB ZFS dataset, mounted separately)
            └── [photos]     (904GB: family photos organized by year)
```

### Mount Points

| Mount Point          | ZFS Dataset                   | Size | Used | Available | Mount Type |
| -------------------- |-------------------------------|------|------|-----------|------------|
| /                    | pve-vm--115--disk--0          | 3.9G | 893M | 2.8G      | ext4       |
| /srv/fileshare       | zfs-pool/data/fileshare       | 1.5T | 58G  | 1.4T      | zfs        |
| /srv/fileshare/Fotos | zfs-pool/data/fileshare/Fotos | 2.3T | 904G | 1.4T      | zfs        |

**Note:** The Fotos directory appears both as a directory within /srv/fileshare AND as a separate mount point. The separate mount takes precedence, providing dedicated ZFS dataset for photos.

### File Ownership

All files and directories under /srv/fileshare are owned by:

- **User:** willemjan (UID: 1001)
- **Group:** willemjan (GID: 1001)
- **Permissions:** 0755 (directories), 0644 (files)

---

## Network Configuration

### IP Configuration

**File:** /etc/network/interfaces

``` text
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.168.2.66/24
    gateway 192.168.2.254
```

### Network Details

- **IPv4 Address:** 192.168.2.66/24
- **IPv4 Gateway:** 192.168.2.254
- **IPv6 Address:** fd7e:852b:f2ea:c6dc:be24:11ff:feae:43e4/64 (dynamic)
- **IPv6 Gateway:** fe80::1 (link-local)
- **DNS:** 192.168.2.53
- **MAC Address:** bc:24:11:ae:43:e4
- **MTU:** 1500

### Network Environment

Known devices on the same subnet (192.168.2.0/24):

- 192.168.2.53 (DNS server)
- 192.168.2.55 (Nextcloud server)
- 192.168.2.61 (Unknown Proxmox VM)
- 192.168.2.63 (Immich server)
- 192.168.2.66 (This Samba container)
- 192.168.2.100 (Unknown device)
- 192.168.2.146 (Unknown device)
- 192.168.2.254 (Gateway)

---

## Samba Configuration

### Samba Version

- **Package:** samba 2:4.17.12+dfsg-0+deb12u4
- **Source:** Debian 12 (bookworm) repositories
- **Installed:** 2026-07-09 (container creation)
- **Last Modified:** 2026-07-19 13:04:34 UTC

### Configuration File

**File:** /etc/samba/smb.conf

```ini
[global]
   workgroup = WORKGROUP
   server string = samba
   netbios name = SAMBA
   security = user
   map to guest = never
   server min protocol = SMB2
   logging = file
   log level = 1

[fileshare]
   path = /srv/fileshare
   valid users = willemjan
   read only = no
   force user = willemjan
   create mask = 0664
   directory mask = 0775
   vfs objects = shadow_copy2
   shadow: snapdir = .zfs/snapshot
   shadow: sort = desc
   shadow: format = autosnap_%Y-%m-%d_%H:%M:%S_daily
   shadow: localtime = yes

[documents]
   path = /srv/fileshare
   valid users = willemjan
   read only = no
   force user = willemjan
   create mask = 0664
   directory mask = 0775
   veto files = /Fotos/
   delete veto files = no
```

### Samba Features

#### Shadow Copy (Previous Versions)

- **Enabled:** Yes (via shadow_copy2 VFS module)
- **Snapshot Directory:** .zfs/snapshot
- **Snapshot Format:** autosnap_%Y-%m-%d_%H:%M:%S_daily
- **Sort Order:** Descending (newest first)
- **Time Format:** Local time

**Note:** This allows Windows clients to access previous versions of files through the "Previous Versions" tab in file properties, leveraging ZFS snapshots from the Proxmox host.

#### Share Access Control

- **Authentication:** User-based (security = user)
- **Guest Access:** Disabled (map to guest = never)
- **Valid User:** willemjan (only user with access)
- **Force User:** All files created as willemjan

#### Share Separation

- **fileshare:** Full access to all files including Fotos
- **documents:** Access to fileshare BUT Fotos directory is hidden (veto files)
  - This allows different access patterns for different use cases
  - Nextcloud likely uses the documents share to exclude photos
  - Immich likely uses direct mount or fileshare to access photos

### Samba User

| Parameter             | Value                                         |
|-----------------------|-----------------------------------------------|
| **Username**          | willemjan                                     |
| **Full Name**         | Willem-Jan                                    |
| **UID**               | 1001                                          |
| **SID**               | S-1-5-21-1701036458-298671065-3949196478-1000 |
| **Domain**            | SAMBA                                         |
| **Password Last Set** | 2022-09-11 10:56:30 UTC                       |
| **Password Expires**  | Never                                         |

**Important:** The Samba password is separate from the system password. Use `smbpasswd willemjan` to change.

### Running Services

| Service          | Status           | Description                | Start Time              |
|------------------|------------------|----------------------------|-------------------------|
| smbd             | active (running) | Samba SMB Daemon           | 2026-09-08 05:27:22 UTC |
| nmbd             | active (running) | Samba NMB (NetBIOS) Daemon | 2026-09-08 05:27:21 UTC |
| ssh              | active (running) | SSH Server                 | 2026-09-08 05:27:23 UTC |
| cron             | active (running) | Cron Daemon                | 2026-09-08 05:27:22 UTC |
| postfix          | active (running) | Mail Transport Agent       | 2026-09-08 05:27:22 UTC |
| dbus             | active (running) | D-Bus System Message Bus   | Boot                    |
| systemd-journald | active (running) | Journal Service            | Boot                    |

---

## File System Layout

### Directory Structure

``` text
/srv/
└── fileshare/                          (Mounted from zfs-pool/data/fileshare)
    ├── 109408463.pdf                      (1.7M)
    ├── Adreslijst/                      (929K)
    ├── Albelli Fotoboeken/              (726M)
    ├── BG rapporten/                    (4.9M)
    ├── Beelden knie 20-6-23/           (23M)
    ├── DJKNETSCH QUIZ.mp4              (653M)
    ├── Downloads/                       (1.1M)
    ├── Eline-studie/                   (7.5G)
    ├── Eline-werk/                     (12M)
    ├── Example.md
    ├── Fotos/                          (904G, Separate ZFS mount)
    │   ├── 2011_07_Eerste dag camera/
    │   ├── 2011_08_Zomervakantie/
    │   ├── 2011_10_huldiging eline majorette/
    │   ├── 2011_10_vakantie herfst/
    │   ├── 2012_04_koninginnedag/
    │   ├── 2012_05_Familie Hockey Toernooi/
    │   ├── 2012_08_Frankrijk/
    │   ├── 2013_02_Verjaardag/
    │   ├── 2013_04_Foto's visbakfeest/
    │   ├── 2013_12_Sinterklaas/
    │   ├── 2013_12_Volharding Chris/
    │   ├── 2014_01_Voetgolf/
    │   ├── 2014_06_Kings of Leon/
    │   ├── 2014_08_Bram 50 jaar/
    │   ├── 2014_09_Wereldhavendagen/
    │   ├── 2014_09_bruiloft + voetbal/
    │   └── [50+ subdirectories organized by year/event]
    ├── Financieel/                     (15M)
    ├── Fletcher voucher
    ├── Fletcher voucher.pdf
    ├── Floor Fysio nota 10 rittenkaart 149744.docx.pdf
    ├── Gebruiksaanwijzing-Elle-TENS-2-Handleiding-NL-2020.pdf
    ├── Gedeelde documenten/             (1.3M)
    ├── Huis/                           (89M)
    ├── Nextcloud flyer.pdf
    ├── Readme.md
    ├── Rondreis amerika/
    ├── Videos/
    ├── WJ-fietsen/
    ├── WJ-homelab/
    ├── WJ-kerk/
    ├── WJ-studie/
    ├── WJ-werk/
    └── Zorgdossier kraamzorg thuis.pdf
```

### Storage Usage Summary

| Category | Size | Notes |
|----------|------|-------|
| **Total Fileshare (excluding Fotos)** | ~85 GB | Documents, videos, downloads |
| **Fotos** | 904 GB | Family photos |
| **Grand Total** | ~985 GB | Combined data |
| **Available Space** | ~1.4 TB | On ZFS pool |

### Important Files

| File | Size | Last Modified | Purpose |
|------|------|----------------|---------|
| /srv/fileshare/Readme.md | 4.5K | 2026-09-22 | User documentation |
| /srv/fileshare/Example.md | 4.5K | 2026-09-22 | Example file |
| /srv/fileshare/Nextcloud flyer.pdf | 2.4M | 2026-09-22 | Nextcloud documentation |

---

## Security Configuration

### Access Control

- **SSH Access:** Enabled, key-based authentication only
- **SSH Users:** root (key-based from Proxmox host)
- **SSH Key:** Ed25519 key with comment "proxmox"
- **Firewall:** None configured (container relies on host firewall)
- **Samba Security:** User-level authentication
- **Valid Samba User:** willemjan (UID 1001)

### System Users

| User       | UID   | GID   | Home  | Shell       | Notes                       |
|------------|-------|-------|-------|-------------|-----------------------------|
| root       | 0     | 0     | /root | /bin/bash   | System administrator        |
| willemjan  | 1001  | 1001  | (none)| /bin/false  | Samba user, no shell access |
| sync       | 4     | 65534 | /bin  | /bin/sync   | System user                 |

### File Permissions

- **/srv/fileshare:** 0755, owned by willemjan:willemjan
- **Files:** 0644, owned by willemjan:willemjan
- **Directories:** 0755, owned by willemjan:willemjan

---

## Monitoring and Maintenance

### System Health

- **Current Uptime:** 18+ days (as of 2026-09-26)
- **Load Average:** 0.89, 0.91, 0.91 (1, 5, 15 minutes)
- **Memory Usage:** ~19 MiB / 1.0 GiB (1.9%)
- **Swap Usage:** ~11 MiB / 512 MiB (2.1%)
- **Root Disk Usage:** 893 MiB / 3.9 GiB (24%)

### Running Processes

### Log Files

| Log File | Location | Purpose |
| ---------- | ---------- | --------- |
| Samba Logs | /var/log/samba/ | Samba service logs |
| Samba Log | /var/log/samba/log.smbd | SMB daemon log |
| Samba NMB Log | /var/log/samba/log.nmbd | NetBIOS daemon log |
| System Logs | /var/log/syslog | System messages |
| APT Logs | /var/log/apt/ | Package management |
| History Log | /var/log/apt/history.log | Update history |
| Journal | /var/log/journal/ | systemd journal |

---

## Update Procedures

### Current Package Status

As of 2026-09-26:

- **Upgradable Packages:** 47
- **Security Updates:** Included in above
- **Distribution:** Debian 12 (bookworm) - oldstable

**Pending Updates Include:**

``` text
base-files, bash, bind9-dnsutils, bind9-host, bind9-libs, distro-info-data, dpkg,
inetutils-telnet, krb5-locales, libc-bin, libc-l10n, libc6, libcap2, libcap2-bin,
libgcrypt20, libgnutls30, libgssapi-krb5-2, libk5crypto3, libkrb5-3,
libkrb5support0, libnghttp2-14, libnss-systemd, libpam-modules,
libpam-modules-bin, libpam-runtime, libpam-systemd, libpam0g, libssl3,
libsystemd-shared, libsystemd0, libudev1, libxml2, locales, login, openssh-client,
openssh-server, openssh-sftp-server, openssl, passwd, python3-urllib3, sed, ssh,
systemd, systemd-sysv, systemd-timesyncd, tzdata, udev
```

### Quick Update Commands

```bash
# Connect to container
ssh root@samba

# Check for updates
apt update
apt list --upgradable

# Apply updates
apt upgrade -y
apt autoremove -y
apt clean

# Restart services
systemctl restart smbd nmbd

# Verify
systemctl status smbd nmbd
smbclient -L localhost -U willemjan
```

### Configure Unattended-Upgrades (Recommended)

To enable automatic security updates:

```bash
# Install unattended-upgrades
apt install unattended-upgrades

# Enable automatic security updates
cat > /etc/apt/apt.conf.d/20auto-upgrades << 'EOF'
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
EOF

# verify systemd timers
systemctl list-timers --all 'apt-daily*' --no-pager

# verify settings
apt-config dump | grep -E 'APT::Periodic::(Update-Package-Lists|Unattended-Upgrade)'

# Configure what to update (security only)
cat > /etc/apt/apt.conf.d/50unattended-upgrades << 'EOF'
Unattended-Upgrade::Allowed-Origins {
    "${distro_id}:${distro_codename}";
    "${distro_id}:${distro_codename}-security";
};
Unattended-Upgrade::Automatic-Reboot "false";
Unattended-Upgrade::Remove-Unused-Dependencies "true";
EOF

# Enable the service
systemctl enable --now unattended-upgrades

# dry-run
apt-config dump | grep -E 'APT::Periodic::(Update-Package-Lists|Unattended-Upgrade)' unattended-upgrade --dry-run --debug

# test reboot pending
test -f /var/run/reboot-required && cat /var/run/reboot-required || echo "No reboot required"

# install mail sending
apt install bsd-mailx postfix

# test local mail delivery
printf 'Test email from %s\n' "$(hostname)" | mail -s "Debian unattended-upgrades mail test" wulsspaans@gmail.com
```

### Update Frequency Recommendation

| Component | Frequency | Notes |
|-----------|-----------|-------|
| **Security Updates** | Daily | Automated via unattended-upgrades |
| **Package Updates** | Weekly | Manual review and update |
| **Distribution Upgrade** | As needed | Debian 12 -> 13 (trixie) when stable |
| **Container Reboot** | Monthly | After major updates |

### Post-Update Verification

After any update, verify:

1. **Samba Services:**

   ```bash
   systemctl status smbd nmbd
   smbclient -L localhost -U willemjan
   ```

2. **Mount Points:**

   ```bash
   mount | grep zfs-pool
   df -h /srv/fileshare
   ```

3. **Network Connectivity:**

   ```bash
   ping 192.168.2.254
   ping 192.168.2.55
   ping 192.168.2.63
   ```

4. **File Access:**

   ```bash
   ls -la /srv/fileshare/Fotos | head
   ls -la /srv/fileshare | head
   ```

---

## Backup and Recovery

### Current Backup Strategy

**Note:** Based on inspection, no backup scripts or configurations are present in the container. Backup responsibility lies with:

1. **Proxmox Host:** ZFS snapshots of the underlying datasets
2. **External Systems:** Immich and Nextcloud may have their own backup mechanisms

### Recommended Backup Strategy

#### 1. ZFS Snapshots (Proxmox Host)

On the Proxmox host, configure automated ZFS snapshots:

```bash
# Example: Daily snapshots with 7 day retention
pvesh set /storage/local-lvm/privileges --name zfs-snapshot \
  --type dataset --dataset zfs-pool/data/fileshare --max-snapshots 7 --schedule daily
```

Or use the Proxmox web interface:
- Datacenter > Storage > zfs-pool > ZFS > Add Snapshot

#### 2. Container Configuration Backup

Regularly backup the container configuration:

```bash
# From Proxmox host
pct backup 115 --notes "Samba container config backup"
```

#### 3. Data Backup (Optional)

For additional safety, implement rsync-based backups to external storage:

```bash
# Example: Backup to external NAS (from Proxmox host)
rsync -avz --delete /tank/zfs-pool/data/fileshare/ \
  backup-server:/backup/samba/fileshare/
```

### Recovery Procedures

#### Scenario 1: Container Failure

1. **Verify data integrity on Proxmox host:**
   ```bash
   zfs list -r zfs-pool/data/fileshare
   ```

2. **Restore container from backup:**
   ```bash
   pct restore 115 /var/lib/vz/dump/pct-115-20260926.tar.gz
   ```

3. **Verify mounts:**
   ```bash
   # After container starts
   mount | grep zfs-pool
   ```

4. **Restart services:**
   ```bash
   systemctl restart smbd nmbd
   ```

#### Scenario 2: Data Corruption

1. **List available ZFS snapshots:**
   ```bash
   zfs list -t snapshot zfs-pool/data/fileshare
   ```

2. **Restore from ZFS snapshot:**
   ```bash
   zfs rollback zfs-pool/data/fileshare@autosnap_2026-09-25_00:00:00_daily
   ```

3. **Or restore individual files:**
   ```bash
   # From within container
   cp .zfs/snapshot/autosnap_2026-09-25_00:00:00_daily/path/to/file \
     /srv/fileshare/path/to/file
   ```

#### Scenario 3: Accidental Deletion

1. **Check ZFS snapshots:**
   ```bash
   zfs list -t snapshot zfs-pool/data/fileshare
   ```

2. **Restore file from snapshot:**
   ```bash
   # Find the file in snapshot
   ls .zfs/snapshot/<snapshot-name>/srv/fileshare/
   
   # Copy back
   cp .zfs/snapshot/<snapshot-name>/srv/fileshare/path/to/file \
     /srv/fileshare/path/to/file
   ```

---

## Troubleshooting

### Common Issues and Solutions

#### Issue: Cannot Connect to Samba Share

**Symptoms:** Connection timeout, authentication failure

**Diagnosis:**
```bash
# Check if Samba is running
systemctl status smbd nmbd

# Check network connectivity
ping 192.168.2.66

# Check Samba configuration syntax
testparm
smbd -t
```

**Solutions:**
1. Restart Samba services:
   ```bash
   systemctl restart smbd nmbd
   ```

2. Verify user credentials:
   ```bash
   smbpasswd -e willemjan
   ```

3. Check firewall on client and host

#### Issue: Mount Points Not Available

**Symptoms:** /srv/fileshare is empty or missing

**Diagnosis:**
```bash
# Check mount status
mount | grep zfs-pool

# Check if ZFS datasets exist (from Proxmox host)
zfs list | grep fileshare
```

**Solutions:**
1. Check if Proxmox host is running:
   ```bash
   ping 192.168.2.254
   ```

2. Check ZFS pool status on Proxmox:
   ```bash
   zpool status
   ```

3. Remount if needed:
   ```bash
   # From Proxmox host
   zfs mount -a
   ```

4. Restart container:
   ```bash
   # From Proxmox host
   pct restart 115
   ```

#### Issue: Permission Denied on Files

**Symptoms:** Cannot write to shares, permission errors

**Diagnosis:**
```bash
# Check file ownership
ls -la /srv/fileshare/

# Check Samba permissions
smbclient //localhost/fileshare -U willemjan -c "ls"
```

**Solutions:**
1. Verify force user setting:
   ```bash
   grep "force user" /etc/samba/smb.conf
   ```

2. Check and fix file permissions:
   ```bash
   chown -R willemjan:willemjan /srv/fileshare/
   find /srv/fileshare -type d -exec chmod 0755 {} \;
   find /srv/fileshare -type f -exec chmod 0644 {} \;
   ```

#### Issue: High Memory or CPU Usage

**Symptoms:** System slow, OOM errors

**Diagnosis:**
```bash
free -h
top
```

**Solutions:**
1. Check for memory leaks:
   ```bash
   ps aux --sort=-%mem | head
   ```

2. Restart services:
   ```bash
   systemctl restart smbd
   ```

3. Check Samba connections:
   ```bash
   smbstatus
   ```

#### Issue: Previous Versions Not Working

**Symptoms:** No previous versions visible in Windows

**Diagnosis:**
```bash
# Check shadow_copy2 configuration
grep shadow /etc/samba/smb.conf

# Check ZFS snapshots exist (from Proxmox host)
ls /zfs-pool/data/fileshare/.zfs/snapshot/ 2>/dev/null
```

**Solutions:**
1. Verify ZFS snapshots on Proxmox host:
   ```bash
   zfs list -t snapshot zfs-pool/data/fileshare
   ```

2. Check snapshot naming matches configuration:
   ```bash
   # Current config expects: autosnap_%Y-%m-%d_%H:%M:%S_daily
   # If using different naming, update smb.conf:
   shadow: format = <your-snapshot-format>
   ```

3. Ensure snapshots are accessible:
   ```bash
   # On Proxmox host
   zfs set canmount=on zfs-pool/data/fileshare
   zfs set canmount=on zfs-pool/data/fileshare/Fotos
   ```

4. Check snapshot directory permissions:
   ```bash
   chmod -R 0755 /srv/fileshare/.zfs
   chown -R willemjan:willemjan /srv/fileshare/.zfs
   ```

#### Issue: Nextcloud or Immich Cannot Access Files

**Symptoms:** Nextcloud/Immich show errors accessing files

**Diagnosis:**
```bash
# Check if files are accessible locally
ls -la /srv/fileshare/
ls -la /srv/fileshare/Fotos/

# Check if Samba shares are accessible
smbclient //localhost/fileshare -U willemjan
smbclient //localhost/documents -U willemjan
```

**Solutions:**
1. Verify Nextcloud is using the correct share:
   - Nextcloud should use [documents] share to exclude Fotos
   - Immich should use [fileshare] or direct mount to access Fotos

2. Check mount points on Nextcloud/Immich servers

3. Test SMB connection from Nextcloud/Immich:
   ```bash
   smbclient //192.168.2.66/fileshare -U willemjan
   ```

---

## Appendices

### Appendix A: Container Identification

| Method | Command | Result |
|--------|---------|--------|
| Hostname | `hostname` | samba |
| FQDN | `hostname -f` | samba.local |
| IP Address | `ip a show eth0` | 192.168.2.66/24 |
| MAC Address | `cat /sys/class/net/eth0/address` | bc:24:11:ae:43:e4 |
| Container ID | From /dev/mapper/pve-vm--115--disk--0 | 115 |

### Appendix B: ZFS Dataset Details

| Dataset | Mount Point | Size | Used | Available | Device |
|---------|-------------|------|------|----------|--------|
| zfs-pool/data/fileshare | /srv/fileshare | 1.5TB | 58GB | 1.4TB | 0,51 |
| zfs-pool/data/fileshare/Fotos | /srv/fileshare/Fotos | 2.3TB | 904GB | 1.4TB | 0,54 |

### Appendix C: File Access Patterns

**Immich Server (192.168.2.63):**
- Accesses: /srv/fileshare/Fotos
- Purpose: Family photo management and AI-based photo organization
- Likely mount: NFS or direct bind mount from Proxmox host
- Expected: Full access to all photo directories

**Nextcloud Server (192.168.2.55):**
- Accesses: /srv/fileshare (excluding Fotos)
- Purpose: Document management and sync
- Likely uses: Samba share [documents] with veto on Fotos
- Expected: Access to all files except Fotos directory

### Appendix D: Important Dates

| Date | Event |
|------|-------|
| 2022-09-11 | Samba user willemjan password last set |
| 2025-09-07 | apt sources.list last modified |
| 2026-07-09 ~19:28 | Container created |
| 2026-07-09 19:29:50 | Fileshare mount created |
| 2026-07-19 13:04 | Samba configuration last modified |
| 2026-08-10 | Container reboot |
| 2026-08-18 | Container reboot (multiple) |
| 2026-09-08 05:27 | Container reboot, network config updated |
| 2026-09-22 | Latest file modifications |
| 2026-09-26 | Documentation created |

### Appendix E: Relevant File Paths

| File | Purpose |
|------|---------|
| /etc/samba/smb.conf | Samba configuration |
| /etc/network/interfaces | Network configuration |
| /etc/apt/sources.list | Package repository configuration |
| /etc/passwd | System users |
| /etc/shadow | User passwords |
| /root/.ssh/authorized_keys | SSH authorized keys |
| /srv/fileshare/ | Main data directory |
| /srv/fileshare/Fotos/ | Photos directory |
| /var/log/samba/ | Samba logs |

### Appendix F: Service Dependencies

1. **Proxmox Host** - Must be running for ZFS datasets
2. **Network Infrastructure** - Gateway 192.168.2.254, DNS 192.168.2.53
3. **Downstream Services** - Immich (192.168.2.63), Nextcloud (192.168.2.55)

---

## Quick Reference Commands

### Connect
```bash
ssh root@samba
ssh root@192.168.2.66
```

### Check Status
```bash
uptime
free -h
df -h
mount | grep zfs-pool
systemctl status smbd nmbd
```

### Check Samba
```bash
smbd -t
testparm
smbclient -L localhost -U willemjan
smbstatus
```

### Check Updates
```bash
apt update
apt list --upgradable
apt upgrade -s
```

### Restart Services
```bash
systemctl restart smbd nmbd
systemctl restart ssh
```

---

## Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-09-26 | Infrastructure Documentation | Initial documentation |

---

**Document Control**  
**Owner:** Willem-Jan  
**Next Review:** 2027-09-26

---

**END OF DOCUMENT**
