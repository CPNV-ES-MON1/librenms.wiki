# Gestion des logs — Serveur LibreNMS

> Stack : Ubuntu 24.04 · Nginx · MariaDB 10.11 · LibreNMS

---

## 1. Identification des logs

### Nginx
| Fichier | Contenu |
|---|---|
| `/var/log/nginx/access.log` | Toutes les requêtes HTTP (IP, URL, code HTTP, user-agent) |
| `/var/log/nginx/error.log` | Erreurs Nginx (config, permissions, PHP, 502...) |

### MariaDB
| Fichier | Contenu |
|---|---|
| `/var/log/mysql/mariadb.log` | Démarrages, arrêts, erreurs serveur |
| `/var/log/mysql/mariadb-slow.log` | Requêtes lentes (> 2 secondes) |

### LibreNMS (applicatif)
| Fichier | Contenu |
|---|---|
| `/opt/librenms/logs/librenms.log` | Logs applicatifs généraux, résultats de polling SNMP par device |
| `/opt/librenms/logs/poller_wrapper.log` | Exécution du daemon de polling (durées, erreurs) |
| `/opt/librenms/logs/discovery_wrapper.log` | Découverte automatique des équipements |
| `/opt/librenms/logs/daily.log` | Tâches journalières (nettoyage BDD, mises à jour) |
| `/opt/librenms/logs/maintenance.log` | Tâches de maintenance planifiées |

---

## 2. Configuration des logs MariaDB

Les paramètres suivants ont été ajoutés dans `/etc/mysql/mariadb.conf.d/50-server.cnf` :

```ini
[mysqld]
innodb_file_per_table=1
lower_case_table_names=0

# Log d'erreurs
log_error = /var/log/mysql/mariadb.log

# Slow query log
slow_query_log = 1
slow_query_log_file = /var/log/mysql/mariadb-slow.log
long_query_time = 2

# General log désactivé en prod (trop verbeux)
general_log = 0
```

Création du dossier et des permissions :

```bash
sudo mkdir -p /var/log/mysql
sudo chown mysql:mysql /var/log/mysql
sudo systemctl restart mariadb
```

---

## 3. Rotation des logs

### Nginx
Rotation incluse par défaut à l'installation. Config : `/etc/logrotate.d/nginx`

### MariaDB
Rotation incluse par défaut. Config : `/etc/logrotate.d/mariadb`

| Paramètre | Valeur |
|---|---|
| Fréquence | Mensuelle |
| Rétention | 6 mois |
| Taille max | 500 Mo (rotation forcée) |
| Taille min | 50 Mo (pas de rotation en dessous) |
| Compression | Activée (`compress` + `delaycompress`) |

### LibreNMS
Rotation incluse par défaut. Config : `/etc/logrotate.d/librenms`

| Paramètre | Valeur |
|---|---|
| Fréquence | Hebdomadaire |
| Rétention | 6 semaines |
| Compression | Activée |
| Utilisateur | `librenms:librenms` |

---

## 4. Niveau de verbosité

### Nginx
Modifiable dans `/etc/nginx/nginx.conf` :

```nginx
# Niveaux : debug, info, notice, warn, error, crit, alert, emerg
error_log /var/log/nginx/error.log warn;
```

```bash
sudo nginx -t && sudo systemctl reload nginx
```

### MariaDB
Le niveau de verbosité est contrôlé via `log_warnings` dans `50-server.cnf` :

```ini
log_warnings = 2  # 0=off, 1=erreurs, 2=erreurs+warnings
```

Le slow query log permet d'ajuster le seuil de détection :

```ini
long_query_time = 2  # en secondes
```

### LibreNMS

```bash
# Voir le niveau actuel
/opt/librenms/lnms config:get loglevel

# Modifier le niveau
/opt/librenms/lnms config:set loglevel warning
```

Niveaux disponibles (du plus au moins verbeux) : `debug` → `info` → `warning` → `error`

> En production, `warning` est recommandé.

---

## 5. Commandes utiles

```bash
# Suivre les logs en temps réel
tail -f /var/log/nginx/error.log
tail -f /var/log/mysql/mariadb.log
tail -f /opt/librenms/logs/librenms.log

# Chercher des erreurs
grep -i "error" /opt/librenms/logs/librenms.log | tail -20
grep " 500 " /var/log/nginx/access.log | tail -10

# Tester la rotation manuellement
sudo logrotate -d /etc/logrotate.d/mariadb    # simulation
sudo logrotate -f /etc/logrotate.d/mariadb    # forcer
```
