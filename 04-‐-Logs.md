Identifier les logs
Nginx
bash# Logs d'accès et d'erreurs
ls -lh /var/log/nginx/
# access.log  → toutes les requêtes HTTP
# error.log   → erreurs Nginx (404, 502, config...)
MySQL / MariaDB
bashls -lh /var/log/mysql/
# error.log   → démarrages, erreurs, requêtes lentes
LibreNMS (applicatif)
bashls -lh /opt/librenms/logs/
# librenms.log      → logs applicatifs généraux
# polling-debug.log → debug du polling SNMP
Logs système (journald)
bashjournalctl -u nginx --since today
journalctl -u mysql --since today