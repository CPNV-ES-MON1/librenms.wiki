<img width="1132" height="826" alt="diagram-export-08 05 2026-10_36_33" src="https://github.com/user-attachments/assets/2074be19-b562-49ba-9f7a-a58dfbf0d7d4" />

| Name | IP Address       | Services | Open Ports |
| ------- | --------- | ------ | ------- |
| MON-SRV-LIN    | 10.0.2.10  | PHP, Mariadb, Nginx| 6556, 80   |
| MON-CLI-LIN  | 10.0.2.11  | Check-MK Agent  | 6556 |
| MON-CLI-WIN  | 10.0.2.12  | Check-MK Agent  | 6556 |
| API-GATEWAY  | 10.0.2.13  | Check-MK Agent  | 6556 |

Ouvrir port 6556 pour l'agent : https://docs.librenms.org/Extensions/Agent-Setup/

Ouvrir le port 80 pour l'interface web "Configure Web server" : https://docs.librenms.org/Installation/Install-LibreNMS/?utm_source=chatgpt.com#configure-php-fpm 