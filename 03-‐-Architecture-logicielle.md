<img width="1378" height="1075" alt="diagram-export-12 06 2026-14_49_08" src="https://github.com/user-attachments/assets/0da48dac-03c2-40b4-ab36-8fe6b8a57935" />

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