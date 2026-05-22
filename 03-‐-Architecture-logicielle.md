
<img width="1369" height="982" alt="diagram-export-22 05 2026-14_42_00" src="https://github.com/user-attachments/assets/cd04e157-2279-46b0-bea6-714b74014ca3" />

| Name | IP Address | OS | Services |
| ---- | ---------- | -- | -------- |
| MON-SRV-LIN    | 10.0.2.10 | Ubuntu 24.04  | MariaDB<br>Nginx|
| MON-CLI-LIN  | 10.0.2.11 | Debian 13  | Check-MK Agent  |
| MON-CLI-WIN  | 10.0.2.12 | Windows Server 2025  | Check-MK Agent  |
| API-GATEWAY  | 10.0.2.13 | Debian 13  | Check-MK Agent  |

Ouvrir port 6556 pour l'agent : https://docs.librenms.org/Extensions/Agent-Setup/

Ouvrir le port 80 pour l'interface web "Configure Web server" : https://docs.librenms.org/Installation/Install-LibreNMS/?utm_source=chatgpt.com#configure-php-fpm

Stable version pour Mariadb : https://linuxsecurity.com/howtos/secure-my-webserver/installing-securing-mariadb

Transport telegram : https://docs.librenms.org/Alerting/Transports/Telegram/