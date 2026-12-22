# Nextcloud Apache image with PHP smbclient for Proxmox SMB External Storage
FROM nextcloud:35.0.4-apache

RUN apt-get update \
 && apt-get install -y --no-install-recommends smbclient libsmbclient-dev \
 && pecl install smbclient \
 && docker-php-ext-enable smbclient \
 && rm -rf /var/lib/apt/lists/*
