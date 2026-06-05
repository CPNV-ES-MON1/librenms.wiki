## Critères d'acceptation pour le serveur de monitoring
Ajout du client sur le serveur LibreNMS :
- `Sudo su – librenms `</br>
- `cd /opt/librenms/`</br>
- `./lnms device:add --v2c -c public 10.229.37.251`

## Scénario
- Installation des paquets nécessaires pour le scénario :
  - `sudo apt update && sudo apt install stress -y` (Outil pour le stress)
  - `sudo apt install sysstat -y` (Outil pour l'affichage des statistiques)
- Vérification de la charge avant la réel mise en charge : 
  - watch -n 2 "sar 1 1 | grep -E 'CPU|Average'"
- Stress de la machine :
  - `stress --cpu 1 --timeout 60`
- Affichage de la charge pendant le stress :
  - `stress --cpu 1 --timeout 60`
- Vérification sur le dashboard