
<img width="936" height="719" alt="diagram-export-20 05 2026-14_55_52" src="https://github.com/user-attachments/assets/4ecc0816-9119-44b6-b81d-c8669eca41ab" />

| Name | OS       | Services | Open Ports |
| ------- | --------- | ------ | ------- |
| MON-SRV-LIN    | Ubuntu 24.04  | LibreNMS 26.1.1, Glpi 11.0, PHP 8.3, Mariadb 10.11, Nginx| 6556, 80   |
| MON-CLI-LIN  | Debian 13  | Check-MK Agent  | 6556 |
| MON-CLI-WIN  | Windows Server 2025  | Check-MK Agent  | 6556 |
| API-GATEWAY  | Debian 13  | Check-MK Agent  | 6556 |

Ouvrir port 6556 pour l'agent : https://docs.librenms.org/Extensions/Agent-Setup/

Ouvrir le port 80 pour l'interface web "Configure Web server" : https://docs.librenms.org/Installation/Install-LibreNMS/?utm_source=chatgpt.com#configure-php-fpm

Choisir la release de libreNMS : https://docs.librenms.org/General/Releases/

Stable version pour Mariadb : https://linuxsecurity.com/howtos/secure-my-webserver/installing-securing-mariadb

Version PHP pour Ubuntu 24.04 : https://doc.ubuntu-fr.org/php

Prérequis GLPI : https://www.it-connect.fr/installation-pas-a-pas-de-glpi-10-sur-debian-12/