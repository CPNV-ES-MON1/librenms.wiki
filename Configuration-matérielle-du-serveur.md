# Configuration matérielle du serveur

[Hardware Requirement ](https://deepwiki.com/librenms/librenms/1.1-system-requirements-and-installation#hardware-requirements)
| Devices | CPU       | Memory | Storage |
| ------- | --------- | ------ | ------- |
| 1-20    | 2+ Cores  | 4GB+   | 20GB+   |
| 20-200  | 4+ Cores  | 8GB+   | 50GB+   |
| 200-500 | 8+ Cores  | 16GB+  | 100GB+  |
| 500+    | 16+ Cores | 32GB+  | 200GB+  |





## 

## Extension php requises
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

Extension php : https://github.com/librenms/librenms/blob/master/composer.json
