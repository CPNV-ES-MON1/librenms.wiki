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

### Ram retenue : 4GO
La documentation LibreNMS recommande 4 Go pour 1 à 20 équipements. Avec notre périmètre, la consommation réelle tourne autour de 2 à 2,5 Go, les 4 Go offrent une marge confortable pour les pics de charge (polling simultané, requêtes web, mises à jour).

## Espace disque
Le stockage se répartit en trois zones fonctionnelles : le système d'exploitation, l'application LibreNMS, et les données (base de données MariaDB + fichiers RRD des métriques).

### Répartition recommandée

| Zone                          | Chemin                | Espace alloué | Justification                                      |
|-------------------------------|------------------------|---------------|----------------------------------------------------|
| Système d'exploitation        | /                      | 15 Go         | Ubuntu 22.04 + paquets système                    |
| Application LibreNMS          | /opt/librenms          | 3 Go          | Code source, vendor PHP, logs                     |
| Base de données               | /var/lib/mysql         | 5 Go          | Faible volume pour < 20 équipements               |
| Fichiers RRD (métriques)      | /opt/librenms/rrd      | 5 Go          | ~200–500 Mo réels pour 20 équipements             |
| Marge / swap                  | —                      | 2 Go          | Swap et espace de manœuvre                        |
| TOTAL                         | —                      | ~30 Go        | Confortable pour le périmètre projet              |

### Type de stockage
* Développement : HDD ou SSD, aucune contrainte à cette échelle.
* Staging : SSD recommandé, RRDtool effectue des écritures aléatoires fréquentes, un SSD améliore la réactivité même pour peu d'équipements.

### Disque retenu
30 GO SSD pour le staging. Pour le développement, 20 Go suffisent (HDD acceptable). Le SSD est conseillé par la communauté LibreNMS dès que possible, indépendamment du volume de données.

## Dépendances logicielles 
### Stack principale
| Composant | Version min. | Rôle                                              |
|-----------|--------------|---------------------------------------------------|
| PHP       | 8.2+         | Moteur applicatif de LibreNMS                     |
| MariaDB   | 10.5+        | Stockage de la configuration et des alertes       |
| Nginx     | Stable       | Serveur web (recommandé officiellement)           |
| Python    | 3.6+         | Scripts de polling et plugins                     |

| Composant | Version min. | Rôle                                               |
|-----------|--------------|----------------------------------------------------|
| RRDtool   | 1.4+         | Stockage des métriques horodatées                  |
| Net-SNMP  | 5.7+         | Polling des équipements (SNMP v1/v2c/v3)           |
| Git       | —            | Téléchargement et mises à jour de LibreNMS         |
| Composer  | —            | Gestion des dépendances PHP (vendor/)              |

### Extension php requises
Ces extensions sont vérifiées automatiquement par le script validate.php de LibreNMS. Elles doivent toutes être présentes avant l'installation.

| Extension PHP        | Utilité concrète                                              |
|----------------------|---------------------------------------------------------------|
| curl                | Appels API externes (alertes, webhooks)                      |
| gd                  | Génération de graphiques dans l'interface web                |
| json                | Communication interne et API REST LibreNMS                   |
| mbstring            | Gestion des noms d'équipements avec caractères spéciaux      |
| pcre                | Expressions régulières pour le parsing SNMP et les alertes   |
| pdo + pdo_mysql     | Accès à la base de données MariaDB                           |
| session             | Gestion des sessions utilisateurs dans l'interface web       |
| simplexml + xml     | Parsing des MIB SNMP et des réponses XML                     |
| zlib                | Compression des données échangées                            |

### Extensions php optionnels 

| Extension | Utilité                                              | Priorité       |
|-----------|------------------------------------------------------|----------------|
| posix     | Gestion des processus UNIX du dispatcher de polling  | Recommandée    |
| memcached | Cache des sessions et requêtes fréquentes            | Optionnelle    |
| gmp       | Calculs réseau IPv6 et BGP                           | Optionnelle    |
| ldap      | Authentification via Active Directory/LDAP          | Selon besoin   |

Source extension php : https://github.com/librenms/librenms/blob/master/composer.json

## Récapitulatif — Spécifications par environnement
### Environnement de développement 
| Paramètre               | Valeur              | Note                                                        |
|------------------------|---------------------|-------------------------------------------------------------|
| OS                     | Ubuntu 22.04 LTS    |                                                             |
| Type de machine        | VM locale           | VirtualBox, VMware, Proxmox ou WSL2                         |
| CPU                    | 2 vCPU              | Minimum recommandé officiel                                 |
| RAM                    | 4 Go                | Recommandation officielle pour < 20 équipements             |
| Disque                 | 20 Go (HDD ou SSD)  | OS : 15 Go + données : 5 Go                                 |
| Réseau                 | NAT + SSH           | Accès SSH depuis l'hôte                                     |
| Équipements supervisés | < 20                | Tests fonctionnels uniquement                               |

### Environnement de staging 
| Paramètre               | Valeur               | Note                                                             |
|------------------------|----------------------|------------------------------------------------------------------|
| OS                     | Ubuntu 22.04 LTS     |                                                                  |
| Type de machine        | VM ou VPS            | Proxmox, cloud, bare metal                                       |
| CPU                    | 2 vCPU               | Identique au dev — charge très faible                            |
| RAM                    | 4 Go                 | Marge confortable pour conditions réelles                        |
| Disque                 | 30 Go SSD            | OS : 15 Go + données : 15 Go (marge incluse)                     |
| Réseau                 | Accès SNMP UDP/161   | Joignabilité des équipements supervisés requise                  |
| Équipements supervisés | < 20                 | Conditions proches de la production finale                        |
| Services additionnels  | rrdcached            | Recommandé pour réduire les I/O                                  |

## Références
* Installation officielle LibreNMS : 
https://docs.librenms.org/Installation/Install-LibreNMS/
* Exemples de configurations matérielles (communauté) : 
https://docs.librenms.org/Support/Example-Hardware-Setup/
* Dépôt GitHub LibreNMS : 
https://github.com/librenms/librenms
* Forum communautaire : 
https://community.librenms.org/





# Architecture logicielle