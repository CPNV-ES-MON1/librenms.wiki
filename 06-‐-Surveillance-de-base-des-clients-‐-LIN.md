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

## Critères techniques :
Protocole :
- Utilisation de SNMP et autorisation du port 161 sur le client
- Test du protocole :
  - Blocage du port 161 et vérification :

Logs :
- Les logs mentionnant les transactions entre client et serveur données sont identifiés.
- Vérification des logs :
   - Pour vérifier on va bloquer le port a nouveau pour prouver les logs : `sudo iptables -A INPUT -p udp --dport 161 -j DROP`
   - Vérification des logs `tail -f /opt/librenms/logs/librenms.log` (7 secondes)
   - Vérification sur le client : `sudo journalctl -u snmpd -n 20`
   - Vérification du timeout :
      -  sudo su - librenms
      - /opt/librenms/lnms config:get snmp.timeout
      - /opt/librenms/lnms config:get snmp.retries
   - Comparaison entre le client Linux et Windows :
      - time snmpwalk -v2c -c public -t 1 -r 5 10.229.37.251
      - time snmpwalk -v2c -c public -t 1 -r 5 10.229.37.250

Persistance des données :
  - Vérification de la persistance des données via la base de données :
     - `mysql -u librenms -p librenms -e "SELECT d.hostname, p.processor_usage, m.mempool_descr, m.mempool_used, m.mempool_free FROM devices d LEFT JOIN processors p ON d.device_id=p.device_id LEFT JOIN mempools m ON d.device_id=m.device_id WHERE d.device_id IN (2,4);"`
 - Supprimer le blocage pare-feu : `sudo iptables -D INPUT 1`
