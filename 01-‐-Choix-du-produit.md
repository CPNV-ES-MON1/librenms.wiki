## Critères
### Qualité de la documentation vs la communauté
Le portail officiel offre de nombreuses sources comme:
* [Lien vers le site communautaire](https://community.librenms.org/)
* [Lien vers le github du projet](https://github.com/librenms/librenms/issues)
* [Lien vers la documentation du produit](https://docs.librenms.org/)
* [Lien vers le discord du projet](https://discord.gg/librenms)

Voici quelques liens vers des problèmes de la communauté qui ont été résolu :
* [Azure SSO Issue](https://community.librenms.org/t/librenms-azure-sso-stops-working-after-some-time-microsoft-driver-not-supported/29183)
* [Transport input field missing](https://community.librenms.org/t/no-transports-input-field-when-editing-alert-rule/29227)
* [PHP Error Issue](https://community.librenms.org/t/solved-php-error-null-parameter/29056)</br>

### Mise à jour récente
Le produit est souvent mis à jour sur GitHub [pratiquement 1 commit par jour](https://github.com/librenms/librenms/commits/master/) et il possède également des [releases récentes](https://github.com/librenms/librenms/releases/tag/26.4.1) qui sont donc des versions «stables du produit».

### Popularité du produit
LibreNMS reste quand même un outil de monitoring assez connu avec environ 51k téléchargement via [Packagist](https://insights.linuxfoundation.org/project/librenms?end=2026-05-01&start=2025-05-01&timeRange=past365days) qui est « le dépôt officiel de packages PHP ce qui est assez énorme car ça ne prend pas en compte les installations Docker, Linux ou les git clones. Partant du principe que cette stat n’est pas complète LibreNMS dépasse surement plus de 100k téléchargement dans le monde ce qui en fais un produit assez populaire.

### Ergonomie des interfaces graphiques
LibreNMS possède une interface assez simple d’utilisation mais ce n’est pas une interface « belle/moderne ». Mais le fais que ça soit assez simple d’utilisation rend l’interface très ergonomique. Pour vérifier ces différents points j’ai utilisé la [version démo de LibreNMS](https://www.librenms.org/#try) pour tester par moi-même et j’ai également vérifier les [images disponibles sur leurs site web](https://www.librenms.org/#screenshots).

## Contraintes techniques
* LibreNMS

| Critère | Source | Evaluation |
|-----------|-----------|-----------|
| Self-hosting sur une distribution Linux  | [LibreNMS Installation](https://docs.librenms.org/Installation/Install-LibreNMS/#prepare-linux-server)  | 👍 |
| Licence complète jusqu'à la fin du module  | [LibreNMS Licence](https://github.com/librenms/librenms#license)  | 👍 |
| Dispose d'un agent pour Linux |  [Check_MK Agent for Linux](https://docs.librenms.org/Extensions/Agent-Setup/#linux-bsd)| 👍  |
| Dispose d'un agent pour Windows | [Check_MK Agent for Windows](https://docs.librenms.org/Extensions/Agent-Setup/#windows) | 👍  |

## Fonctionnalités

| Critère | Source | Evaluation |
|-----------|-----------|-----------|
| Gestion d'accès au niveau d'un Dashboard | [Dashboard Authorizations](https://docs.librenms.org/Extensions/Authorization/)  | 👍 |
| Surveillances des métriques de bases comme CPU, RAM, NETWORK  | [Mem/CPU Information](https://docs.librenms.org/Developing/os/Mem-CPU-Information/)<br>[Entities processors](https://docs.librenms.org/Alerting/Entities/#processors)</br> <br>[Network Map](https://docs.librenms.org/Extensions/Network-Map/)</br>  | 👍 |
| Capacité d'agir sur des hôtes distants (gestion de services, récupération de log) |  [Logs Management](https://docs.librenms.org/API/Logs/) [API transport](https://docs.librenms.org/Alerting/Transports/Api/) <br>[Webhook script](https://chrisberkhout.com/blog/simple-webhook/)</br> <br>[Transport alert](https://www.reddit.com/r/LibreNMS/comments/mhf53h/alert_transport_to_run_a_python_script/)</br> <br>[Local check script](https://docs.checkmk.com/latest/en/localchecks.html)</br> <br>[LibreNMS 1-Minute Polling](https://docs.librenms.org/Support/1-Minute-Polling/)</br> | *~*  |
| Publier des messages sur des réseaux sociaux |  [Telegram for LibreNMS](https://docs.librenms.org/Alerting/Transports/Telegram/) <br>[Microsoft Teams for LibreNMS](https://docs.librenms.org/Alerting/Transports/Microsoft-Teams/)</br> <br>[Discord for LibreNMS](https://docs.librenms.org/Alerting/Transports/Discord/)</br> <br>[Line API for LibreNMS](https://docs.librenms.org/Alerting/Transports/LINE-API/)</br> | 👍  |
| Gestion de tickets (en s'appuyant sur un outil externe ni nécessaire) | [LibreNMS with GLPI](https://docs.librenms.org/Alerting/Transports/GLPI/) <br>[LibreNMS with Kayako Classic](https://docs.librenms.org/Alerting/Transports/Kayako-Classic/)</br> <br>[LibreNMS with Jira Rest API](https://docs.librenms.org/Alerting/Transports/Jira/)</br> | 👍  |
| Possibilité de surveillance d'environnement conteneurisé | [Docker Stats - LibreNMS](https://docs.librenms.org/Extensions/Applications/Docker%20Stats/) | 👍  |

## Discussion avec un utilisateur de la communauté :
J'ai discuté avec un utilisateur de la communauté pour demander s'il était possible d'agir sur des services d'hôtes distants.

<img width="800" height="419" alt="image (3)" src="https://github.com/user-attachments/assets/c9623d20-df96-4b76-b2b3-12d48c77adfa" />

