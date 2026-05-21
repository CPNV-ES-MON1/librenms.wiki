
<img width="936" height="658" alt="diagram-export-21 05 2026-09_19_38" src="https://github.com/user-attachments/assets/976859fa-08a8-4c43-9ec1-b1b998bf4e4c" />

| Name | IP Address | OS | Services | Open Ports |
| ---- | ---------- | -- | -------- | ---------- |
| MON-SRV-LIN    | 10.0.2.10 | Ubuntu 24.04  | LibreNMS 26.1.1<br>Glpi 11.0<br>PHP 8.3<br>Mariadb 10.11<br>Nginx 1.24<br>Python 3.12<br>RrdTool 1.7.2| 80<br>6556   |
| MON-CLI-LIN  | 10.0.2.11 | Debian 13  | Check-MK Agent  | 6556 |
| MON-CLI-WIN  | 10.0.2.12 | Windows Server 2025  | Check-MK Agent  | 6556 |
| API-GATEWAY  | 10.0.2.13 | Debian 13  | Check-MK Agent  | 6556 |

Ouvrir port 6556 pour l'agent : https://docs.librenms.org/Extensions/Agent-Setup/

Ouvrir le port 80 pour l'interface web "Configure Web server" : https://docs.librenms.org/Installation/Install-LibreNMS/?utm_source=chatgpt.com#configure-php-fpm

Choisir la release de libreNMS : https://docs.librenms.org/General/Releases/

Stable version pour Mariadb : https://linuxsecurity.com/howtos/secure-my-webserver/installing-securing-mariadb

Version PHP pour Ubuntu 24.04 : https://doc.ubuntu-fr.org/php

Prérequis GLPI : https://www.it-connect.fr/installation-pas-a-pas-de-glpi-10-sur-debian-12/

Transport telegram : https://docs.librenms.org/Alerting/Transports/Telegram/

Version nginx : https://rafftechnologies.com/learn/tutorials/install-nginx-ubuntu-24-04

Version Python : https://linuxize.com/post/how-to-install-python-on-ubuntu-24-04/

Version rrdtools : https://www.ubuntuupdates.org/package/core/noble/universe/base/rrdtool?utm_source=chatgpt.com