# Configuration matérielle du serveur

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

[]
## [Required PHP Extensions](https://github.com/librenms/librenms/blob/a60af7ae/composer.json#L16-L83)

Commande : curl gd json mbstring pcre pdo session simplexml xml zlib




