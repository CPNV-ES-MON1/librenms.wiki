# Gestion Alertes
LibreNMS GLPI : https://docs.librenms.org/Alerting/Transports/GLPI/

# Gestion Firewall
Refuser un port
```bash
sudo ufw deny 80
```

Voir règles firewall
```bash
sudo ufw status verbose
```

# Logs
Voir logs envoyés
```bash
curl -H 'X-Auth-Token: 680ebd80840bacbb3485827b3b9c06b9' localhost/api/v0/logs/alertlog/:hostname
```

Initier session
```bash
curl -X GET   -H "Authorization: user_token 680ebd80840bacbb3485827b3b9c06b9"   -H "App-Token: kf2M312OUX5NOj2BuQuaVeyhGvtmyl1fcXpjd9Le"   "http://10.0.2.14:8080/api.php/v1/initSession"
```

Voir tickets créés
```bash
curl -X GET   -H "Session-Token: xxx"   -H "App-Token: kf2M312OUX5NOj2BuQuaVeyhGvtmyl1fcXpjd9Le"   "http://10.0.2.14:8080/api.php/v1/Ticket/" | jq
```

# Commandes SQL

Sélectionner DB
```sql
sudo mysql -u root librenms
```

Voir les alertes
```sql
SELECT al.time_logged, ar.name, al.state, d.hostname  FROM alert_log al  JOIN alert_rules ar ON al.rule_id = ar.id  JOIN devices d ON al.device_id = d.device_id ORDER BY al.time_logged DESC;
```

# Script installation GLPI
```bash
#!/bin/bash

# ==============================================================================
# GLPI 11 INSTALLER - UBUNTU + DIRECT ACCESS
# ==============================================================================

# Stop script on first error
set -e

# Check if running as root
if [ "$EUID" -ne 0 ]; then 
  echo -e "\033[0;31mPlease run as root.\033[0m"
  exit 1
fi

# --- Configuration Variables ---
GLPI_VERSION="11.0.5"
DB_NAME="glpidb"
DB_USER="glpiuser"
DB_PASS="Passw0rd" # <--- CHANGE THIS
GLPI_LANG="fr_FR"            
GLPI_URL="https://github.com/glpi-project/glpi/releases/download/${GLPI_VERSION}/glpi-${GLPI_VERSION}.tgz"
INSTALL_DIR="/mnt/glpi-disk/glpi"
RETENTION_DAYS=14
PHP_VERSION="8.3" 

# Colors
GREEN='\033[0;32m'
CYAN='\033[0;36m'
RED='\033[0;31m'
NC='\033[0m'

echo -e "${CYAN}Starting GLPI Installation (Version ${GLPI_VERSION})...${NC}"

# ==============================================================================
# 1. SYSTEM, DEPENDENCIES & REPOS
# ==============================================================================
echo -e "${GREEN}[1/9] Updating system and dependencies...${NC}"

apt-get update -q

# !!! FIX: Added 'sudo' to the list below !!!
apt-get install -y wget gnupg2 lsb-release ca-certificates apt-transport-https unzip acl cron sudo

# Configure PHP Repository Manually
echo -e "${GREEN}[+] Configuring PHP Repository...${NC}"
rm -f /etc/apt/trusted.gpg.d/sury-php.gpg
wget -qO - https://packages.sury.org/php/apt.gpg | gpg --dearmor -o /etc/apt/trusted.gpg.d/sury-php.gpg
echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" > /etc/apt/sources.list.d/php.list

apt-get update -q

# Install LAMP Stack
apt-get install -y locales-all 2>/dev/null || apt-get install -y locales
apt-get install -y apache2 mariadb-server \
    php${PHP_VERSION} php${PHP_VERSION}-{curl,gd,mbstring,xml,intl,ldap,bz2,zip,mysql,bcmath,soap,gmp}

# FIX LOCALE
echo -e "${GREEN}[+] Generating Locales...${NC}"
export LANG=fr_FR.UTF-8
export LC_ALL=fr_FR.UTF-8
if command -v locale-gen &> /dev/null; then
    sed -i '/fr_FR.UTF-8/s/^# //g' /etc/locale.gen
    locale-gen
    update-locale LANG=fr_FR.UTF-8
fi

a2enmod rewrite
systemctl start mariadb
systemctl enable mariadb

# ==============================================================================
# 2. DISK MOUNT SETUP
# ==============================================================================
echo -e "${GREEN}[2/9] Setting up secondary disk /dev/nvme1n1...${NC}"

MOUNT_POINT="/mnt/glpi-disk"

# Format sdb if no filesystem detected
if ! blkid /dev/nvme1n1 | grep -q TYPE; then
    echo -e "${CYAN}[+] No filesystem detected on /dev/nvme1n1, formatting as ext4...${NC}"
    mkfs.ext4 -F /dev/nvme1n1
fi

# Create mount point
mkdir -p "$MOUNT_POINT"

# Mount the disk
mount /dev/nvme1n1 "$MOUNT_POINT"

# Persist mount in /etc/fstab (only if not already present)
if ! grep -q "/dev/nvme1n1" /etc/fstab; then
    UUID=$(blkid -s UUID -o value /dev/nvme1n1)
    echo "UUID=${UUID}  ${MOUNT_POINT}  ext4  defaults,nofail  0  2" >> /etc/fstab
    echo -e "${CYAN}[+] Ajouté dans /etc/fstab (UUID=${UUID})${NC}"
fi

echo -e "${GREEN}[+] Disk mounted at ${MOUNT_POINT}${NC}"

# ==============================================================================
# 3. DATABASE SETUP
# ==============================================================================
echo -e "${GREEN}[2/9] Configuring Database...${NC}"
mysql -e "CREATE DATABASE IF NOT EXISTS ${DB_NAME} CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
mysql -e "CREATE USER IF NOT EXISTS '${DB_USER}'@'localhost' IDENTIFIED BY '${DB_PASS}';"
mysql -e "GRANT ALL PRIVILEGES ON ${DB_NAME}.* TO '${DB_USER}'@'localhost';"
mysql -e "FLUSH PRIVILEGES;"

# ==============================================================================
# 3. INSTALL GLPI FILES
# ==============================================================================
echo -e "${GREEN}[3/9] Downloading and Extracting GLPI ${GLPI_VERSION}...${NC}"
cd /tmp
rm -f glpi.tgz

wget -q --show-progress "${GLPI_URL}" -O glpi.tgz

if [ $? -ne 0 ]; then
    echo -e "${RED}[!] Download failed. Check internet connection.${NC}"
    exit 1
fi

# Clean previous install
if [ -d "$INSTALL_DIR" ]; then
    rm -rf "$INSTALL_DIR"
fi

tar -xzf glpi.tgz -C /mnt/glpi-disk/

# ==============================================================================
# 4. PHP CONFIGURATION
# ==============================================================================
echo -e "${GREEN}[4/9] Applying PHP Configuration...${NC}"
CONF_DIR="/etc/php/${PHP_VERSION}/apache2/conf.d"
CLI_CONF_DIR="/etc/php/${PHP_VERSION}/cli/conf.d"

create_php_conf() {
    local target_dir=$1
    if [ -d "$target_dir" ]; then
        cat > "$target_dir/99-glpi-custom.ini" <<EOF
upload_max_filesize = 20M
post_max_size = 20M
max_execution_time = 300
max_input_vars = 5000
memory_limit = 512M
session.cookie_httponly = on
date.timezone = Europe/Paris
EOF
    fi
}
create_php_conf "$CONF_DIR"
create_php_conf "$CLI_CONF_DIR"

# ==============================================================================
# 5. APACHE VHOST (DIRECT ACCESS CONFIG)
# ==============================================================================
echo -e "${GREEN}[5/9] Configuring Apache for Root Access...${NC}"

# Disable default site
a2dissite 000-default.conf > /dev/null 2>&1

# Create new GLPI VirtualHost
cat > /etc/apache2/sites-available/glpi.conf <<EOF
<VirtualHost *:80>
    ServerAdmin admin@localhost
    DocumentRoot /mnt/glpi-disk/glpi/public

    <Directory /mnt/glpi-disk/glpi/public>
        Options FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
EOF

# Enable the new site
a2ensite glpi.conf

# ==============================================================================
# 6. ROUTING FIX
# ==============================================================================
echo -e "${GREEN}[6/9] Fixing Routing...${NC}"
mkdir -p /mnt/glpi-disk/glpi/public

# .htaccess for Root Base
cat > /mnt/glpi-disk/glpi/public/.htaccess <<EOF
<IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteBase /
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteRule . index.php [L]
</IfModule>
EOF

# ==============================================================================
# 7. PERMISSIONS & INSTALL
# ==============================================================================
echo -e "${GREEN}[7/9] Setting Permissions & Installing DB...${NC}"

chown -R www-data:www-data ${INSTALL_DIR}
find ${INSTALL_DIR} -type d -exec chmod 755 {} \;
find ${INSTALL_DIR} -type f -exec chmod 644 {} \;
chmod -R 775 ${INSTALL_DIR}/config ${INSTALL_DIR}/files ${INSTALL_DIR}/marketplace

cd ${INSTALL_DIR}

echo -e "${CYAN}Running installation console as www-data user...${NC}"

# Now this will work because we installed sudo in step 1
sudo -u www-data \
    php bin/console glpi:database:install \
    --db-host=localhost \
    --db-name=${DB_NAME} \
    --db-user=${DB_USER} \
    --db-password=${DB_PASS} \
    --default-language=${GLPI_LANG} \
    --force \
    --no-interaction

# ==============================================================================
# 8. SECURITY HARDENING
# ==============================================================================
echo -e "${GREEN}[8/9] Removing install files...${NC}"
rm -f "${INSTALL_DIR}/install/install.php"
rm -f "${INSTALL_DIR}/public/install/install.php"

# ==============================================================================
# 9. RESTART SERVICES
# ==============================================================================
echo -e "${GREEN}[9/9] Restarting Apache...${NC}"
systemctl restart apache2

# ==============================================================================
# FINAL OUTPUT
# ==============================================================================
IP_ADDR=$(hostname -I | cut -d' ' -f1)

echo -e "============================================================"
echo -e "${GREEN}GLPI ${GLPI_VERSION} INSTALLATION COMPLETE${NC}"
echo -e "============================================================"
echo -e "1. Access GLPI: ${CYAN}http://${IP_ADDR}/${NC}"
echo -e "2. Default User: ${CYAN}glpi${NC} / Password: ${CYAN}glpi${NC}"
echo -e "============================================================" <<EOF
```
