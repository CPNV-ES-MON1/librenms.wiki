## OS : Ubuntu 24.04

Installation complète de stack LEMP documentée sur Ubuntu 24.04 (Nginx + MySQL/MariaDB + PHP-FPM) :
[Vultr](https://docs.vultr.com/how-to-install-nginx-mysql-php-lemp-stack-on-ubuntu-24-04)
[Raff](https://rafftechnologies.com/learn/tutorials/set-up-lemp-stack-ubuntu-24-04)
[massiveGrid](https://massivegrid.com/blog/lemp-stack-ubuntu-24-04/)

Meilleur version pour un stack LEMP : 
[DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-install-linux-nginx-mysql-php-lemp-stack-on-ubuntu#which-ubuntu-version-should-i-use-for-lemp)
[massiveGrid](https://massivegrid.com/blog/ubuntu-22-04-vs-24-04-vps/)
[computingforgeeks](https://computingforgeeks.com/ubuntu-2404-vs-2204-comparison)

Version moderne des composants
Ubuntu 24.04 inclut des versions récentes importantes :
PHP plus récent (meilleure performance + sécurité)
Kernel Linux plus récent (meilleure gestion I/O et réseau)
Stack système plus optimisé

Pour un LEMP, ça veut dire :
PHP-FPM plus rapide (Pour faire le lien plus rapide entre le serveur web et le code php)
Meilleure gestion mémoire
Meilleure performance réseau (Nginx)

[Storage & Ram Requirement](https://ubuntu.com/server/docs/reference/installation/system-requirements/#:~:text=Storage,of%20those%20scenarios%3A) : 5GB Minimum & 1.5GB Ram 


## [Hardware Requirement ](https://deepwiki.com/librenms/librenms/1.1-system-requirements-and-installation#hardware-requirements)
| Devices | CPU       | Memory | Storage |
| ------- | --------- | ------ | ------- |
| 1-20    | 2+ Cores  | 4GB+   | 20GB+   |
| 20-200  | 4+ Cores  | 8GB+   | 50GB+   |
| 200-500 | 8+ Cores  | 16GB+  | 100GB+  |
| 500+    | 16+ Cores | 32GB+  | 200GB+  |

## [Software Requirement ](https://deepwiki.com/librenms/librenms/1.1-system-requirements-and-installation#software-requirements)
| Requirement   | Minimum Version               |
| ------------- | ----------------------------- |
| PHP           | 8.2+                          |
| MySQL/MariaDB | 10.5+                         |
| Web Server    | NGINX (recommended) or Apache |
| Python        | 3.6+                          |
| RRDtool       | 1.4+                          |
| SNMP          | Net-SNMP 5.7+                 |

[C'est quoi RDDTools](https://rrdtool.org/rrdtool/doc/rrdtool.en.html) : "Il vous permet d’enregistrer et d’analyser les données que vous collectez à partir de toutes sortes de sources de données."

[C'est quoi SNMP](https://www.fortinet.com/fr/resources/cyberglossary/simple-network-management-protocol)

## [Required PHP Extensions](https://github.com/librenms/librenms/blob/a60af7ae/composer.json#L16-L83)

Commande : curl gd json mbstring pcre pdo session simplexml xml zlib

## GLPI
[LEMP](https://deepwiki.com/glpi-project/glpi/1.1-installation-and-setup#:~:text=for%20existing%20installations.-,System%20Requirements,standard%20LAMP/LEMP%20stack%20with%20specific%20PHP%20extensions%20and%20database%20configurations.,-PHP%20Requirements) : OK 

RAM : A minimum of 2 vCPU and 2 GB of RAM runs fine for a few hundred assets. Plan on 4 GB of RAM once the inventory agent starts pushing hardware data into the database and the helpdesk sees real ticket volume.
[ComputinForGeeks](https://computingforgeeks.com/how-to-install-glpi-on-ubuntu-linux/#google_vignette)

[Storage](https://docs.klutch.sh/guides/open-source-software/glpi/#:~:text=Plugin%20configurations-,Recommended%20Volume%20Sizes,Small%20Organization%20(%3C%20100%20users)%3A%2010%2D20%20GB,-Medium%20Organization%20(100)) : 10-20GB Minimum for a small organization


| Minimum version|
| ------------- |
| [PHP](https://glpi-install-fr.readthedocs.io/fr/latest/prerequisites.html#:~:text=module%20is%20required.-,PHP,8.2,-Note)           |
| [MySQL/MariaDB](https://glpi-install-fr.readthedocs.io/fr/latest/prerequisites.html#:~:text=about%20session%20configuration.-,Base%20de%20donn%C3%A9es,10.6,-Note) |

[Extension requise pour GLPI](https://glpi-install-fr.readthedocs.io/fr/latest/prerequisites.html#:~:text=Extensions%20obligatoires,OAuth%202.0%20authentication.)

## Décision finale
| Service | Version               |
| ------------- | ----------------------------- |
| PHP           | 8.3                          |
| MariaDB | 10.11                        |
| Web Server    | NGINX 1.24 |
| Python        | 3.12                          |
| RRDtool       | 1.7.2                          |
| SNMP          | Net-SNMP 5.7                 |
| [GLPI](https://github.com/glpi-project/glpi/releases/)| 11.0.7                |

### LibreNMS Server
| Devices | CPU       | Memory | Storage |
| ------- | --------- | ------ | ------- |
| 1-20    | 2 Cores  | 6GB   | 30GB   |

### GLPI Server
| CPU       | Memory | Storage |
| --------- | ------ | ------- |
| 2 Cores  | 2GB   | 15GB   |








