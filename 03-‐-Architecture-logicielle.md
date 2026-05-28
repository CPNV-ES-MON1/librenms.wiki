
<img width="1298" height="958" alt="diagram-export-28 05 2026-11_29_39" src="https://github.com/user-attachments/assets/f5cbe753-753e-4659-a1a2-dee33cfa2b5f" />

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