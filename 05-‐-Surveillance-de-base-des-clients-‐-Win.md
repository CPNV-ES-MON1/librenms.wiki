## Critères d'acceptation pour le serveur de monitoring
Ajout du client sur le serveur LibreNMS :
- `Sudo su – librenms `</br>
- `cd /opt/librenms/`</br>
- `./lnms device:add --v2c -c public 10.229.37.250`

Fréquence de récupération des métriques est abaissées à 1 min ou moins
Commande faites sur le serveur LinreNMS :
- `sudo sed -i 's|^[^#]*poller-wrapper\.py 16|* * * * *   librenms    /opt/librenms/cronic /opt/librenms/poller-wrapper.py 16|' /etc/cron.d/librenms`
- `sudo systemctl restart cron`

## Scénario (mise en charge de la ram)
