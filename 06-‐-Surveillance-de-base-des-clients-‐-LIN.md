## Critères d'acceptation pour le serveur de monitoring
Ajout du client sur le serveur LibreNMS :
- `Sudo su – librenms `</br>
- `cd /opt/librenms/`</br>
- `./lnms device:add --v2c -c public "ip du client"`

## Scénario
- Installation des paquets nécessaires pour le scénario :
  - `sudo apt update && sudo apt install stress -y` (Outil pour le stress)
  - `sudo apt install sysstat -y` (Outil pour l'affichage des statistiques)
- Vérification de la charge avant la réel mise en charge : 
  - watch -n 2 "sar 1 1 | grep -E 'CPU|Average'"
- Stress de la machine :
  - `stress --cpu 1 --timeout 60`
- Affichage de la charge pendant le stress :
  - `watch -n 2 "sar 1 1 | grep -E 'CPU|Average'"`
- Vérification sur le dashboard

## Critères techniques :
Protocole : 
- Utilisation de SNMP et autorisation du port 161 sur le client
- Test du protocole :
  - Vérification de la connectivité SNMP :
     - snmpwalk -v2c -c public "ip client" 1.3.6.1.2.1.1.1.0
  - Blocage du port 161 et vérification :
     - sudo iptables -A INPUT -p udp --dport 161 -j DROP
     - Vérification sur le dashboard si il est visible
     - Remettre ensuite la règle
     - `sudo iptables -D INPUT 1`
     - Vérification à nouveau snmpwalk -v2c -c public "ip client" 1.3.6.1.2.1.1.1.0
     - Nouvelle vérification du Dashboard
- Preuve de la communication entre le client et le serveur :
  - sudo tcpdump -i any host "ip du client"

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
      - time snmpwalk -v2c -c public -t 1 -r 5 "ip du client linux"
      - time snmpwalk -v2c -c public -t 1 -r 5 "ip du client windows"

- Service de récupération des métriques :
  - Avant de le bloquer je vais vérifier que je reçois bien les métriques en temps réel :
```bash
watch -n 10 '
echo "======= Linux 10.0.2.12 =======";

echo -n "Uptime : ";
snmpget -v2c -c public 10.0.2.12 1.3.6.1.2.1.1.3.0 2>&1 | awk -F": " "{print \$2}";

echo -n "CPU % : ";
idle=$(snmpget -v2c -c public 10.0.2.12 1.3.6.1.4.1.2021.11.11.0 2>/dev/null | awk "{print \$NF}");
if [ -n "$idle" ]; then echo "$((100 - idle))%"; else echo "N/A"; fi;

echo -n "RAM used : ";
memTotal=$(snmpget -v2c -c public 10.0.2.12 1.3.6.1.4.1.2021.4.5.0 2>/dev/null | awk "{print \$NF}");
memAvail=$(snmpget -v2c -c public 10.0.2.12 1.3.6.1.4.1.2021.4.6.0 2>/dev/null | awk "{print \$NF}");

if [ -n "$memTotal" ] && [ -n "$memAvail" ]; then
  used=$((memTotal - memAvail))
  echo "$used KB"
else
  echo "N/A"
fi;

echo -n "RAM total : ";
if [ -n "$memTotal" ]; then echo "$memTotal KB"; else echo "N/A"; fi;
'
```
- Maintenant je vais bloquer le SNMP et vérifier si ça fonctionne :
  - `sudo iptables -A INPUT -p udp --dport 161 -j DROP`
- Avec la commande watch au dessus revérifier les données (normalment timeout)
- Remettre le SNMP :
  - `sudo iptables -D INPUT 1`
- Revérifier avec le watch

Persistance des données :
- Vérification de la persistance des données via le rrdtool :
  - Ram : `rrdtool fetch /opt/librenms/rrd/10.0.2.12/mempool-hrstorage-system-1.rrd AVERAGE --start -24h | \
grep -v "nan" | grep -v "^$" | \
awk '{printf "%s\t%.0f MB used\t%.0f MB free\n", strftime("%Y-%m-%d %H:%M", $1), $2/1024/1024, $3/1024/1024}'`
  - CPU : `ubuntu@ip-10-0-2-10:/opt/librenms$ rrdtool fetch /opt/librenms/rrd/10.0.2.12/processor-hr-196608.rrd AVERAGE --start -24h | \
grep -v "nan" | grep -v "^$" | \
awk '{printf "%s\tCPU: %.1f%%\n", strftime("%Y-%m-%d %H:%M", $1), $2}'`
 - Supprimer le blocage pare-feu : `sudo iptables -D INPUT 1`
