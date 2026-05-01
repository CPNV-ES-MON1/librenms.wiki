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
Pour moins de 20 équipements, la charge CPU est très faible. LibreNMS lance un worker de polling par équipement toutes les 5 minutes ; avec moins de 20 équipements, le dispatcher n'a besoin que de quelques secondes par cycle.

| Paramètre              | Valeur retenue     | Justification                                           |
|------------------------|--------------------|----------------------------------------------------------|
| Environnement DEV      | 2 vCPU             | Suffisant pour < 20 équipements en test                 |
| Environnement STAGING  | 2 vCPU             | Charge réelle légère, 2 cœurs amplement suffisants      |
| Type recommandé        | x86_64 moderne     | Tout CPU récent convient (pas de contrainte spécifique) |

### Pourquoi 2 vCPU ?
La documentation officielle LibreNMS indique 2 cœurs minimum pour 1 à 20 équipements. Le polling de 20 équipements en SNMP représente une charge négligeable, un seul cœur serait techniquement suffisant, mais 2 vCPU garantit une réactivité correcte de l'interface web en parallèle du polling.

## Mémoire RAM 
La RAM est consommée par quatre composants principaux : le système d'exploitation, Nginx + PHP-FPM (interface web), MariaDB (base de données), et RRDcached (cache d'écriture des métriques).

| Composant            | RAM allouée   | Rôle                                      |
|----------------------|---------------|-------------------------------------------|
| OS Ubuntu            | ~400 Mo       | Processus système de base                 |
| Nginx + PHP-FPM      | ~300–500 Mo   | Interface web LibreNMS                    |
| MariaDB              | ~1–1,5 Go     | Base de données + cache InnoDB            |
| RRDcached            | ~100–200 Mo   | Cache d'écriture des fichiers RRD         |
| Polling workers      | ~200 Mo       | Processus SNMP temporaires                |
| TOTAL                | ~2,5 Go utilisés | Marge confortable avec 4 Go           |


# Architecture logicielle