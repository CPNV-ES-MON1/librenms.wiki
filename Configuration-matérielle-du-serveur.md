# Configuration matérielle du serveur

Hardware Requirement 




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
