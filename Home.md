# Choix du produit
## Popularité du produit

# Configuration matériel du serveur

## Introduction et périmètre du projet
Ce document décrit la configuration matérielle et logicielle de la machine qui hébergera LibreNMS dans le cadre de notre projet. Le périmètre est volontairement restreint : moins de 20 équipements réseau supervisés. Les spécifications sont donc dimensionnées au plus juste, sans surprovisionnement inutile.

LibreNMS s'appuie sur une stack LEMP (Linux, Nginx, MariaDB, PHP), complétée par RRDtool pour le stockage des métriques de performance et un scheduler pour le polling SNMP périodique.

## Système d'exploitation
Distribution retenue : Ubuntu 22.04 LTS (Jammy Jellyfish)

* Distribution : Ubuntu 22.04 LTS
* Kernel : Linux 5.15+ (fourni avec Ubuntu 22.04)
* Architecture : x86_64 (64 bits)
* Support jusqu'à : Avril 2027 (LTS — Long Term Support)
* Langue système : en_US.UTF-8
* Timezone : Europe/Zurich

### Pourquoi Ubuntu 22.04 : 
C'est la distribution la plus documentée dans les guides officiels LibreNMS. Elle fournit nativement PHP 8.2+, MariaDB 10.6 et Nginx dans ses dépôts, ce qui simplifie l'installation. Le support LTS garantit des mises à jour de sécurité jusqu'en 2027 sans changer de distribution.

Source : https://docs.librenms.org/Installation/Install-LibreNMS/

## Processeur 

# Architecture logicielle