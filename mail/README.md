# Mail Server LXC Container Documentation

## Overview

This document describes the configuration of the LXC container running at **192.168.2.58** with hostname **mail**. The container hosts a Postfix mail server configured as a SMTP relay through Gmail.

## Container Information

- **Container Name**: mail
- **Hostname**: mail (FQDN: mail.local, mail.zb.lan)
- **IP Address**: 192.168.2.58/24
- **IPv6 Address**: fd7e:852b:f2ea:c6dc:be24:11ff:fefd:1b3b/64
- **MAC Address**: bc:24:11:fd:1b:3b
- **Container Type**: LXC (Proxmox VE)
- **Interface**: eth0@if24

## Operating System

- **Distribution**: Debian GNU/Linux 12 (bookworm)
- **Kernel**: 7.0.14-4-pve (Proxmox VE)
- **Architecture**: x86_64

## Storage

- **Filesystem**: ZFS (zfs-pool/subvol-118-disk-0)
- **Total Size**: 4.0 GB
- **Used**: 414 MB
- **Available**: 3.6 GB
- **Use%**: 11%

## Installed Services

### Mail Server

- **Postfix Version**: 3.7.11-0+deb12u1
- **Status**: Running (systemd service: postfix@-.service)
- **Listening Ports**:
  - 25 (SMTP) - IPv4 and IPv6
  
### Other Services

- **SSH**: OpenSSH 9.2p1 (port 22)
- **Cron**: Running
- **Systemd**: Running (Journal, Logind, Networkd, Timesyncd)
- **D-Bus**: Running

## Postfix Configuration

### Main Configuration (main.cf)

```
smtpd_banner = $myhostname ESMTP $mail_name (Debian/GNU)
biff = no
append_dot_mydomain = no
alias_maps = hash:/etc/aliases
alias_database = hash:/etc/aliases
mydestination = localhost
relayhost = [smtp.gmail.com]:587
mynetworks = 127.0.0.0/8, 192.168.2.0/24
inet_interfaces = all
recipient_delimiter = +
compatibility_level = 2
smtp_sasl_auth_enable = yes
smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
smtp_sasl_security_options = noanonymous
smtp_tls_security_level = encrypt
smtp_tls_CAfile = /etc/ssl/certs/ca-certificates.crt
header_size_limit = 4096000
myhostname = mail.zb.lan
```

### Key Features

- **Relay Host**: Configured to relay all outbound mail through Gmail SMTP (smtp.gmail.com:587)
- **SASL Authentication**: Enabled with credentials stored in `/etc/postfix/sasl_passwd`
- **TLS Encryption**: Enforced for all SMTP connections (`smtp_tls_security_level = encrypt`)
- **Network Access**: Accepts connections from localhost (127.0.0.0/8) and local network (192.168.2.0/24)
- **Aliases**: Basic aliases configured in `/etc/aliases` (postmaster -> root, webmaster -> root)

### SASL Credentials

The file `/etc/postfix/sasl_passwd` contains:
```
[smtp.gmail.com]:587    wulsspaans@gmail.com:urvpqiihlzarsqeh
```

> **Security Note**: This password appears to be in plain text. Consider using a more secure method for storing credentials.

### Master Process (master.cf)

Standard Postfix master configuration with default services (smtp, pickup, cleanup, qmgr, tlsmgr, etc.). No custom transports or additional services configured.

## Network Configuration

### Interfaces

- **eth0**: Connected to Proxmox VE bridge (if24)
- **IPv4**: 192.168.2.58/24
- **IPv6**: fd7e:852b:f2ea:c6dc:be24:11ff:fefd:1b3b/64

### Firewall (nftables)

Currently **no active firewall rules**. The configuration file `/etc/nftables.conf` contains an empty ruleset:

```nft
#!/usr/sbin/nft -f

flush ruleset

table inet filter {
	chain input {
		type filter hook input priority filter;
	}
	chain forward {
		type filter hook forward priority filter;
	}
	chain output {
		type filter hook output priority filter;
	}
}
```

> **Security Recommendation**: Consider adding firewall rules to restrict access to SMTP port (25) to trusted networks only.

## DNS Configuration

### /etc/hosts

```
127.0.0.1		localhost
::1			localhost ip6-localhost ip6-loopback
ff02::1			ip6-allnodes
ff02::2			ip6-allrouters
# --- BEGIN PVE ---
192.168.2.58	mail.local mail
# --- END PVE ---
```

### Hostname

- **Hostname**: mail
- **FQDN**: mail.local (also configured as mail.zb.lan in Postfix)

## Package Management

### APT Sources

```
deb http://deb.debian.org/debian bookworm main contrib
deb http://deb.debian.org/debian bookworm-updates main contrib
deb http://security.debian.org bookworm-security main contrib
```

### Installed Package Count

- **Total Packages**: 286

### Mail-Related Packages

- postfix (3.7.11-0+deb12u1)
- mailutils (1:3.15-4)
- mailutils-common (1:3.15-4)
- libmailutils9

### Database-Related Packages

- libmariadb3 (1:10.11.18-0+deb12u1)
- mariadb-common (1:10.11.18-0+deb12u1)
- mysql-common (5.8+1.1.0)

## System Logs

- **Journal**: systemd journal is active
- **Syslog**: Standard syslog configuration
- **Postfix Logging**: Configured via `/etc/rsyslog.d/postfix.conf` to create a Unix socket in Postfix's chroot
- **Mail Queue**: Currently empty

## Security Considerations

1. **No Firewall**: The container has no active firewall rules
2. **SASL Password**: Gmail credentials stored in plain text in `/etc/postfix/sasl_passwd`
3. **SSH Access**: SSH server is running and accessible
4. **No Fail2ban**: No fail2ban or similar brute-force protection installed
5. **No DNS**: No local DNS server configured

## Current Issues

### Pending Updates (as of 2026-09-22)

Multiple packages have available updates, including:

- **System**: base-files, bash, systemd, libc6, libpam-modules, openssh-server, openssh-client
- **Security**: ca-certificates, openssl, libssl3, libgnutls30, libkrb5-3, tzdata
- **Network**: bind9-dnsutils, bind9-host, bind9-libs, libcurl3-gnutls, libnghttp2-14
- **Python**: python3-httplib2, python3-urllib3
- **Utilities**: dpkg, sed, xz-utils, locales

**Total upgradable packages**: 40+ packages

> **Action Required**: Run `apt update && apt upgrade` to apply security updates.

## Maintenance Instructions

### Updating the LXC Container

#### 1. Update Package Lists

```bash
ssh root@mail
apt-get update
```

#### 2. Upgrade Installed Packages

```bash
apt-get upgrade -y
```

Or for a full distribution upgrade (includes kernel and dependencies):

```bash
apt-get dist-upgrade -y
```

#### 3. Clean Up

Remove old package files:

```bash
apt-get autoremove -y
apt-get clean
```

#### 4. Reboot (if kernel updated)

```bash
reboot
```

### Automated Updates

#### Option A: Unattended Upgrades

Install and configure unattended-upgrades:

```bash
apt-get install unattended-upgrades
cp /usr/share/unattended-upgrades/unattended-upgrades.conf /etc/apt/apt.conf.d/
```

Edit `/etc/apt/apt.conf.d/50unattended-upgrades`:

```
Unattended-Upgrade::Origins-Pattern {
    "origin=Debian,codename=${distro_codename},label=Debian-Security";
};
Unattended-Upgrade::Package-Blacklist {
};
```

Enable the service:

```bash
systemctl enable unattended-upgrades
systemctl start unattended-upgrades
```

#### Option B: Cron Job for Regular Updates

Create `/etc/cron.daily/apt-updates`:

```bash
#!/bin/sh
apt-get update -qq
apt-get upgrade -y -qq
apt-get autoremove -y -qq
apt-get clean -qq
```

Make it executable:

```bash
chmod +x /etc/cron.daily/apt-updates
```

### Monitoring

#### Check Disk Usage

```bash
df -h
```

#### Check Mail Queue

```bash
mailq
```

#### Check Service Status

```bash
systemctl status postfix
systemctl status ssh
```

#### Check Logs

```bash
journalctl -u postfix -f
journalctl -u ssh -f
```

### Backup

#### Backup Postfix Configuration

```bash
tar czvf /root/postfix-backup-$(date +%Y%m%d).tar.gz /etc/postfix /etc/aliases
```

#### Backup SASL Password

```bash
cp /etc/postfix/sasl_passwd /root/sasl_passwd.bak
cp /etc/postfix/sasl_passwd.db /root/sasl_passwd.db.bak
chmod 600 /root/sasl_passwd.bak /root/sasl_passwd.db.bak
```

### Restore

To restore from backup:

```bash
tar xzvf /root/postfix-backup-*.tar.gz -C /
postmap /etc/postfix/sasl_passwd
systemctl restart postfix
```

## Quick Start Commands

### Connect to Container

```bash
ssh root@mail
# or
ssh root@192.168.2.58
```

### Check System Status

```bash
# Check uptime
uptime

# Check running services
systemctl list-units --type=service --state=running

# Check listening ports
ss -tlnp

# Check Postfix status
systemctl status postfix

# Check mail queue
mailq
```

### Test Mail Relay

```bash
echo "Test email" | mail -s "Test Subject" recipient@example.com
```

Check logs:

```bash
tail -f /var/log/syslog | grep postfix
```

## Troubleshooting

### Postfix Not Starting

```bash
# Check for errors
journalctl -u postfix -n 50

# Test configuration
postfix check

# Fix permissions
chmod 600 /etc/postfix/sasl_passwd
postmap /etc/postfix/sasl_passwd
```

### SASL Authentication Failed

1. Verify credentials in `/etc/postfix/sasl_passwd`
2. Regenerate the database:
   ```bash
   postmap /etc/postfix/sasl_passwd
   systemctl restart postfix
   ```
3. Check Gmail account settings (Less secure apps, 2FA)

### Connection Refused on Port 25

Check if Postfix is listening:
```bash
ss -tlnp | grep 25
```

Check firewall:
```bash
nft list ruleset
```

## Container Management (from Proxmox Host)

> **Note**: These commands must be run on the Proxmox VE host (192.168.2.58), not inside the container.

### Start Container

```bash
pct start 118
```

(Assuming container ID is 118 based on the storage path `subvol-118-disk-0`)

### Stop Container

```bash
pct stop 118
```

### Restart Container

```bash
pct restart 118
```

### Update Container

```bash
# Update the container's OS
pct enter 118
apt-get update && apt-get upgrade -y

# Update container template (if needed)
pct pull 118
```

### Backup Container

```bash
# Create backup
pct backup 118 --notes "Regular backup"

# List backups
pct list-backups
```

### Check Container Status

```bash
pct list
pct status 118
```

## Notes

1. The container uses a **Proxmox VE kernel** (7.0.14-4-pve) which is managed by the host
2. The container has **4GB of disk space** allocated on ZFS storage
3. **No swap** is configured for the container
4. The container has been **rebooted several times** (last boot: 2026-09-08)
5. **MariaDB client libraries** are installed but no MariaDB server is running
6. The **sasl_passwd** file contains Gmail credentials - consider rotating these periodically

## Recommendations

1. **Immediate**: Run `apt update && apt upgrade` to apply security patches
2. **Security**: Add firewall rules to restrict SMTP access
3. **Security**: Rotate the Gmail SASL password and store it more securely
4. **Monitoring**: Set up log monitoring for Postfix
5. **Backup**: Implement regular container backups
6. **Documentation**: Document the Gmail account used for relaying
7. **Consider**: Setting up DKIM, SPF, and DMARC for better email deliverability
8. **Consider**: Installing fail2ban for SSH brute-force protection

## File Locations

| File | Purpose |
|------|---------|
| `/etc/postfix/main.cf` | Main Postfix configuration |
| `/etc/postfix/master.cf` | Postfix master process configuration |
| `/etc/postfix/sasl_passwd` | SMTP relay authentication credentials |
| `/etc/postfix/sasl_passwd.db` | Compiled SASL password database |
| `/etc/aliases` | Email alias mappings |
| `/etc/hosts` | Hostname mappings |
| `/etc/nftables.conf` | Firewall configuration |
| `/etc/apt/sources.list` | APT repository sources |
| `/var/log/syslog` | System log (includes Postfix logs) |

## Version Information

| Component | Version |
|-----------|---------|
| Debian | 12 (bookworm) |
| Postfix | 3.7.11-0+deb12u1 |
| OpenSSH | 9.2p1-2+deb12u7 |
| Systemd | 252.39-1~deb12u2 |
| Kernel | 7.0.14-4-pve |

---

*Document generated on 2026-09-22 by Mistral Vibe CLI agent*
*Last updated: 2026-09-22*
