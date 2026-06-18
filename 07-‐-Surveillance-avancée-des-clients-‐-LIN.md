## Scénario (Redémarrage d'un service à distance)

### A faire sur le serveur :
- Sur le serveur générer un clé SSH :
  - `ssh-keygen -t ed25519 -f ~/.ssh/librenms_restart -N ""`

- Copier la clé SSH vers le client :
  - `ssh-copy-id -i ~/.ssh/librenms_restart.pub cpnv@"ip du client"`

- Installation du plugin Nagios
  - `sudo apt install nagios-plugins -y`

- Création d'un script pour redémarrer le service :
  - `sudo nano /opt/librenms/scripts/restart_ntp_client.sh` avec comme contenu :
    - `#!/bin/bash
ssh -i /var/lib/librenms/.ssh/librenms_restart \
    -o StrictHostKeyChecking=no \
    cpnv@10.229.37.251 "sudo systemctl restart ntpsec && echo 'Service restarted OK'"`

- Permissions du script + rendre le script exécutable :
  -  sudo chmod +x /opt/librenms/scripts/restart_ntp_client.sh
  -  sudo chown librenms:librenms /opt/librenms/scripts/restart_ntp_client.sh

- Copier la clé SSH pour le user libreNMS + permissions
  - sudo mkdir -p /var/lib/librenms/.ssh
  - sudo cp /home/cpnv/.ssh/librenms_restart /var/lib/librenms/.ssh/
  - sudo cp /home/cpnv/.ssh/librenms_restart.pub /var/lib/librenms/.ssh/
  - sudo chown -R librenms:librenms /var/lib/librenms/.ssh
  - sudo chmod 600 /var/lib/librenms/.ssh/librenms_restart

- Activer le module services
  - `sudo nano /opt/librenms/config.php` et ajouter ce contenu :
    - `$config['show_services'] = 1;`

- Créer le alert transport
  `- sudo mysql -u librenms -p librenms -e "INSERT INTO alert_transports (transport_name, transport_type, transport_config) VALUES ('Restart NTP', 'program', '{\"program\":\"/opt/librenms/scripts/restart_ntp_client.sh\"}');"`

- Créer la règle d'alert :
  - `sudo mysql -u librenms -p librenms -e "INSERT INTO alert_rules (severity, extra, disabled, name, query, builder) VALUES ('critical', '{\"delay\":\"0\",\"interval\":\"1\",\"mute\":false}', 0, 'NTP Service Down', 'SELECT * FROM services WHERE service_status != 0', '{\"condition\":\"AND\",\"rules\":[{\"id\":\"macros.service\",\"value\":\"1\"},{\"id\":\"services.service_status\",\"operator\":\"not_equal\",\"value\":\"0\"}]}');"`

- Lier le transport à la règle :
  - `sudo mysql -u librenms -p librenms -e "INSERT INTO alert_transport_map (rule_id, transport_or_group_id, target_type) VALUES (9, 3, 'transport');"`

- Création de l'opération : 
  - `sudo mysql -u librenms -p librenms -e "INSERT INTO alert_operations (name, default_operation_step_duration_seconds, notifications_suppressed) VALUES ('Restart NTP', NULL, 0);"`

- Créer le segment de l'opération :
  - `sudo mysql -u librenms -p librenms -e "INSERT INTO alert_operation_segments (alert_operation_id, position, operation_phase, escalation_step_from, escalation_step_to, start_in_seconds, step_duration_seconds) VALUES (3, 0, 'problem', 1, NULL, 0, 0);"`

- Lier le segment au transport :
  - `sudo mysql -u librenms -p librenms -e "INSERT INTO alert_operation_transport_map (segment_id, transport_or_group_id, target_type) VALUES (2, 3, 'single');"`

- Lier l'opération à la rule 9 :
  - `sudo mysql -u librenms -p librenms -e "UPDATE alert_rules SET alert_operation_id=3 WHERE id=9;"`

- Mettre le delay et l'interval à 0 sur la règle 9 :
  - `sudo mysql -u librenms -p librenms -e "UPDATE alert_rules SET extra='{\"mute\":false,\"count\":-1,\"delay\":0,\"invert\":false,\"interval\":0}' WHERE id=9;"`

### A faire sur le client :

- Autoriser cpnv à restart ntpsec sans mot de passe :
  - `echo "cpnv ALL=(ALL) NOPASSWD: /bin/systemctl restart ntpsec" \
  | sudo tee /etc/sudoers.d/librenms-ntp
`
- installer le service pour le test ntpsec :
  - sudo apt install ntpsec -y
  - sudo systemctl enable ntpsec
  - sudo systemctl start ntpsec

### Affichage du service sur le dashboard

Sur la page LibreNMS sous l'onglet services ajout d'un service :

- Name : NTP_Service
- Check Type : ntp_time
- Description : NTP Service check 
- Remote Host : "ip du client"
- Parameters : -w 0.5 -c 1

### Test d'arrêt de service 

- Arrêt du service sur le client :
  - `sudo systemctl stop ntpsec`
- Vérification en commande sur le client :
  - `sudo systemctl status ntpsec`
- Accès au dashboard pour voir l'état se changer en "down"
- Commande pour prouver que l'alert s'exécute sur le client :
  - `sudo mysql -u librenms -p librenms -e "SELECT datetime, message FROM eventlog WHERE type='alert' AND message LIKE '%Issued%' ORDER BY datetime DESC LIMIT 10;"`
- Vérification sur le dashboard de l'état du service 
- Vérification en commande sur le client :
  - `sudo systemctl status ntpsec`

## Critères techniques :
Protocole : 
- Utilisation de SSH sur le port 22 entre serveur LibreNMS et client Linux
- Test du protocole :
  - Blocage du port 22 entrant sur le client :
     - `sudo iptables -A INPUT -p tcp --dport 22 -s "ip du client" -j DROP`
     - Arrêter ntpsec pour déclencher l'alerte :
       - `sudo systemctl stop ntpsec`
     - Attendre ~2 minutes et vérifier que le service reste DOWN (le restart échoue)
     - Remettre la règle :
       - `sudo iptables -D INPUT -p tcp --dport 22 -s "ip du client" -j DROP`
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


