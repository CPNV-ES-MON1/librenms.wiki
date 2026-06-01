# Identifier les logs
## Nginx
Logs d'accès et d'erreurs
- ls -lh /var/log/nginx/
- access.log  → toutes les requêtes HTTP
- error.log   → erreurs Nginx (404, 502, config...)

## MySQL / MariaDB
- ls -lh /var/log/mysql/mariadb.log
- mariadb.log      → démarrages, arrêts, erreurs serveur
- mariadb-slow.log → requêtes lentes (> 2 secondes)

## LibreNMS (applicatif)
- ls -lh /opt/librenms/logs/
- librenms.log      → logs applicatifs généraux
- polling-debug.log → debug du polling SNMP

## Logs système (journald)
- journalctl -u nginx --since today
- journalctl -u mysql --since today