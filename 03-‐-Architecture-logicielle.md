
<img width="936" height="719" alt="diagram-export-20 05 2026-14_55_52" src="https://github.com/user-attachments/assets/4ecc0816-9119-44b6-b81d-c8669eca41ab" />

| Name | IP Address       | Services | Open Ports |
| ------- | --------- | ------ | ------- |
| MON-SRV-LIN    | 10.0.2.10  | PHP, Mariadb, Nginx| 6556, 80   |
| MON-CLI-LIN  | 10.0.2.11  | Check-MK Agent  | 6556 |
| MON-CLI-WIN  | 10.0.2.12  | Check-MK Agent  | 6556 |
| API-GATEWAY  | 10.0.2.13  | Check-MK Agent  | 6556 |

Ouvrir port 6556 pour l'agent : https://docs.librenms.org/Extensions/Agent-Setup/

Ouvrir le port 80 pour l'interface web "Configure Web server" : https://docs.librenms.org/Installation/Install-LibreNMS/?utm_source=chatgpt.com#configure-php-fpm 