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
- `Start-Job {
    $end = (Get-Date).AddMinutes(1)
    while((Get-Date) -lt $end) { $null = 1..500 | ForEach-Object { [math]::Sqrt($_) } }
}`

<br>Vérification via le client en commande de la charge du CPU :</br>
- `Get-Counter '\Processor(_Total)\% Processor Time' -Continuous -SampleInterval 2`
- Vérification via le Dashboard ensuite

## Critères techniques :
Protocole : 
- Utilisation de SNMP et autorisation du port 161 sur le client
- Test du protocole :
  - Blocage du port 161 et vérification :
     - netsh advfirewall firewall add rule name="SNMP-BLOCK" protocol=UDP dir=in localport=161 action=block
     - Vérification sur le dashboard si il est visible
     - Remettre ensuite la règle
     - netsh advfirewall firewall delete rule name="SNMP-BLOCK"
     - Nouvelle vérification du Dashboard
   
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
      - time snmpwalk -v2c -c public -t 1 -r 5 10.229.37.250
      - time snmpwalk -v2c -c public -t 1 -r 5 10.229.37.251

Persistance des données :
  - Vérification de la persistance des données via le rrdtool :
    - Ram :  `rrdtool fetch /opt/librenms/rrd/10.229.37.250/mempool-hrstorage-system-4.rrd AVERAGE --start -24h | grep -v "nan" | grep -v "^$" | grep -v "^mem" | awk '{printf "%s\t%.0f MB used\t%.0f MB free\n", strftime("%Y-%m-%d %H:%M", $1), $2/1024/1024, $3/1024/1024}'`
     - `mysql -u librenms -p librenms -e "SELECT d.hostname, p.processor_usage, m.mempool_descr, m.mempool_used, m.mempool_free FROM devices d LEFT JOIN processors p ON d.device_id=p.device_id LEFT JOIN mempools m ON d.device_id=m.device_id WHERE d.device_id IN (2,4);"`
    - CPU : `rrdtool fetch /opt/librenms/rrd/10.229.37.250/processor-hr-1.rrd AVERAGE --start -24h | grep -v "nan" | grep -v "^$" | grep -v "^pro" | awk '{printf "%s\t%.1f%%\n", strftime("%Y-%m-%d %H:%M", $1), $2}'`
  - Réactivation du SNMP :
     - `netsh advfirewall firewall delete rule name="SNMP-BLOCK"`
