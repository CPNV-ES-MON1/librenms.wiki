## Critères d'acceptation pour le serveur de monitoring
Ajout du client sur le serveur LibreNMS :
- `Sudo su – librenms `</br>
- `cd /opt/librenms/`</br>
- `./lnms device:add --v2c -c public 10.229.37.250`

Fréquence de récupération des métriques est abaissées à 1 min ou moins
Commande faites sur le serveur LinreNMS :
- `sudo sed -i 's|^[^#]*poller-wrapper\.py 16|* * * * *   librenms    /opt/librenms/cronic /opt/librenms/poller-wrapper.py 16|' /etc/cron.d/librenms`
- `sudo systemctl restart cron`

## Scénario
Vérification de la charge avant la réel mise en charge : 
- `Get-Counter '\Processor(_Total)\% Processor Time' -Continuous -SampleInterval 2` 

<br>Commande PowerShell faite sur le client pour la mise en charge du CPU :</br> 
- `Start-Job { $end = (Get-Date).AddMinutes(1); while ((Get-Date) -lt $end) { $null = 1..500000 | ForEach-Object { [math]::Sqrt($_) } } }`

<br>Vérification via le client en commande de la charge du CPU :</br>
- `Get-Counter '\Processor(_Total)\% Processor Time' -Continuous -SampleInterval 2`
- Vérification via le Dashboard ensuite

## Critères techniques :
Protocole : 
- Utilisation de SNMP et autorisation du port 161 sur le client
- Test du protocole :
  - Vérification de la connectivité SNMP :
     - snmpwalk -v2c -c public "ip client" 1.3.6.1.2.1.1.1.0
  - Blocage du port 161 et vérification :
     - netsh advfirewall firewall add rule name="SNMP-BLOCK" protocol=UDP dir=in localport=161 action=block
     - Vérification sur le dashboard si il est visible
     - Remettre ensuite la règle
     - netsh advfirewall firewall delete rule name="SNMP-BLOCK"
     - Vérification à nouveau snmpwalk -v2c -c public "ip client" 1.3.6.1.2.1.1.1.0
     - Nouvelle vérification du Dashboard
- Preuve de la communication entre le client et le serveur :
  - sudo tcpdump -i any host 10.0.2.11
   
Logs :
- Les logs mentionnant les transactions entre client et serveur données sont identifiés.
- Vérification des logs :
   - Pour vérifier on va bloquer le port a nouveau pour prouver les logs : `netsh advfirewall firewall add rule name="SNMP-BLOCK" protocol=UDP dir=in localport=161 action=block`
   - Vérification des logs `tail -f /opt/librenms/logs/librenms.log` (7 secondes)
   - Vérification sur le client : `Get-EventLog -LogName System -Source "*SNMP*" -Newest 20`
   - Vérification du timeout :
      -  sudo su - librenms
      - /opt/librenms/lnms config:get snmp.timeout
      - /opt/librenms/lnms config:get snmp.retries
   - Comparaison entre le client Windows et Linux :
      - time snmpwalk -v2c -c public -t 1 -r 5 "ip client"
      - time snmpwalk -v2c -c public -t 1 -r 5 "ip client"

- Service de récupération des métriques :
  - Avant de le bloquer je vais vérifier que je reçois bien les métriques en temps réel :
```bash
watch -n 10 '
echo "======= Windows 10.0.2.11 =======";

echo -n "Uptime : ";
snmpget -v2c -c public 10.0.2.11 1.3.6.1.2.1.1.3.0 2>&1 | awk -F": " "{print \$2}";

echo -n "CPU % : ";
snmpwalk -v2c -c public 10.0.2.11 1.3.6.1.2.1.25.3.3.1.2 2>&1 | awk "{sum+=\$4; n++} END {if (n>0) print sum/n \"%\"; else print \"N/A\"}";

echo -n "RAM used: ";
used=$(snmpget -v2c -c public 10.0.2.11 1.3.6.1.2.1.25.2.3.1.6.1 2>&1 | awk -F": " "{print \$2}");
unit=$(snmpget -v2c -c public 10.0.2.11 1.3.6.1.2.1.25.2.3.1.4.1 2>&1 | awk -F": " "{print \$2}");
if [ -n "$used" ] && [ -n "$unit" ]; then echo $((used * unit / 1024)) KB; else echo "N/A"; fi;

echo -n "RAM total: ";
total=$(snmpget -v2c -c public 10.0.2.11 1.3.6.1.2.1.25.2.3.1.5.1 2>&1 | awk -F": " "{print \$2}");
if [ -n "$total" ] && [ -n "$unit" ]; then echo $((total * unit / 1024)) KB; else echo "N/A"; fi;
'
```
- Maintenant je vais bloquer le SNMP et vérifier si ça fonctionne :
  - `netsh advfirewall firewall add rule name="SNMP-BLOCK" protocol=UDP dir=in localport=161 action=block`
- Avec la commande watch au dessus revérifier les données (normalment timeout)
- Remettre le SNMP :
  - `netsh advfirewall firewall delete rule name="SNMP-BLOCK"`
- Revérifier avec le watch

Persistance des données :
  - Vérification de la persistance des données via le rrdtool :
    - Ram Physique :  `rrdtool fetch /opt/librenms/rrd/10.0.2.11/mempool-hrstorage-system-3.rrd AVERAGE --start -24h | grep -v "nan" | awk '{printf "%s\t%.0f MB used\t%.0f MB free\n", strftime("%Y-%m-%d %H:%M", $1), $2/1024/1024, $3/1024/1024}'`
    - RAM Virtuel : `rrdtool fetch /opt/librenms/rrd/10.0.2.11/mempool-hrstorage-virtual-2.rrd AVERAGE --start -24h | grep -v "nan" | awk '{printf "%s\t%.0f MB used\t%.0f MB free\n", strftime("%Y-%m-%d %H:%M", $1), $2/1024/1024, $3/1024/1024}'`
    - CPU : `rrdtool fetch /opt/librenms/rrd/10.229.37.250/processor-hr-1.rrd AVERAGE --start -24h | grep -v "nan" | grep -v "^$" | grep -v "^pro" | awk '{printf "%s\t%.1f%%\n", strftime("%Y-%m-%d %H:%M", $1), $2}'`
  - Réactivation du SNMP :
     - `netsh advfirewall firewall delete rule name="SNMP-BLOCK"`
