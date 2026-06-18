## Scénario (Redémarrage d'un service à distance)

### A faire sur le serveur :

- Copier la clé SSH vers le client :
  - `sudo ssh-copy-id -i /var/lib/librenms/.ssh/librenms_restart.pub Administrator@10.229.37.250`

- Création d'un script pour redémarrer le service :
  - `sudo nano /opt/librenms/scripts/restart_w32time_client.sh` avec comme contenu :
    - `#!/bin/bash
ssh -i /var/lib/librenms/.ssh/librenms_restart \
    -o StrictHostKeyChecking=no \
    Administrator@"ip du client" "Restart-Service W32Time; Write-Host 'Service restarted OK'"`

- Permissions du script + rendre le script exécutable :
  -  sudo chmod +x /opt/librenms/scripts/restart_w32time_client.sh
  -  sudo chown librenms:librenms /opt/librenms/scripts/restart_w32time_client.sh

- Créer le alert transport
  `- sudo mysql -u librenms -p librenms -e "INSERT INTO alert_transports (transport_name, transport_type, transport_config) VALUES ('Restart W32Time', 'program', '{\"program\":\"/opt/librenms/scripts/restart_w32time_client.sh\"}');"`

- Création de l'opération : 
  - `sudo mysql -u librenms -p librenms -e "INSERT INTO alert_operations (name, default_operation_step_duration_seconds, notifications_suppressed) VALUES ('Restart W32Time', NULL, 0);"`

- Créer le segment de l'opération :
  - `sudo mysql -u librenms -p librenms -e "INSERT INTO alert_operation_segments (alert_operation_id, position, operation_phase, escalation_step_from, escalation_step_to, start_in_seconds, step_duration_seconds) VALUES (4, 0, 'problem', 1, NULL, 0, 0);"`

- Lier le segment au transport :
  - `sudo mysql -u librenms -p librenms -e "INSERT INTO alert_operation_transport_map (segment_id, transport_or_group_id, target_type) VALUES (3, 4, 'single');"`

- Créer la règle d'alerte :
  - `sudo mysql -u librenms -p librenms -e "INSERT INTO alert_rules (severity, extra, disabled, name, query, builder, alert_operation_id) VALUES ('critical', '{\"mute\":false,\"count\":-1,\"delay\":0,\"invert\":false,\"interval\":0}', 0, 'W32Time Service Down', 'SELECT * FROM devices,services WHERE (devices.device_id = ? AND devices.device_id = services.device_id) AND services.service_status != 0 AND (devices.status = 1 && (devices.disabled = 0 && devices.ignore = 0)) = 1', '{\"condition\":\"AND\",\"rules\":[{\"id\":\"services.service_status\",\"field\":\"services.service_status\",\"type\":\"string\",\"input\":\"text\",\"operator\":\"not_equal\",\"value\":\"0\"},{\"id\":\"macros.device_up\",\"field\":\"macros.device_up\",\"type\":\"integer\",\"input\":\"radio\",\"operator\":\"equal\",\"value\":\"1\"}],\"valid\":true}', 4);"`

### A faire sur le client :

- Démarrer et activer OpenSSH :
  - `Start-Service sshd`
  - `Set-Service -Name sshd -StartupType Automatic`

- Configurer PowerShell comme shell par défaut :
  -  `New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force`

- Créer le fichier authorized_keys pour Administrator :
  - `New-Item -ItemType Directory -Force -Path "C:\ProgramData\ssh"`
  - `$key = "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIJMi4K05MjDYXlo1956qavzvkvYAyqyGqwPOvMclZi7g cpnv@mon-srv-lin"`
  - `Set-Content -Path "C:\ProgramData\ssh\administrators_authorized_keys" -Value $key`
  - `icacls "C:\ProgramData\ssh\administrators_authorized_keys" /inheritance:r /grant "SYSTEM:(F)" /grant "Administrators:(F)"`

- Activer NTP server :
  - w32tm /config /reliable:YES
  - Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\W32Time\TimeProviders\NtpServer" -Name "Enabled" -Value 1
  - Restart-Service W32Time

- Autoriser NTP dans le firewall :
  - New-NetFirewallRule -DisplayName "NTP-IN" -Direction Inbound -Protocol UDP -LocalPort 123 -Action Allow


### Affichage du service sur le dashboard

Sur la page LibreNMS sous l'onglet services ajout d'un service :

- Name : W32Time_Service
- Check Type : ntp_time
- Description : Restart W32Time on the windows clients
- Remote Host : "ip du client"
- Parameters : -w 0.5 -c 1

### Test d'arrêt de service 

- Arrêt du service sur le client :
  - `Stop-Service W32Time`
- Vérification en commande sur le client :
  - `Get-Service W32Time`
- Accès au dashboard pour voir l'état se changer en "down"
- Commande pour prouver que l'alert s'exécute sur le client :
  - `sudo mysql -u librenms -p librenms -e "SELECT datetime, message FROM eventlog WHERE type='alert' AND message LIKE '%Issued%' ORDER BY datetime DESC LIMIT 5;"`
- Vérification sur le dashboard de l'état du service 
- Vérification en commande sur le client :
  - `Get-Service W32Time`


## Critères techniques :
Protocole : 
- Utilisation de SSH sur le port 22 entre serveur LibreNMS et client Linux
- Test du protocole :
  - Blocage du port 22 entrant sur le client :
     - `New-NetFirewallRule -DisplayName "SSH-BLOCK" -Direction Inbound -Protocol TCP -LocalPort 22 -RemoteAddress "ip du client" -Action Block`
     - Arrêter W32Time pour déclencher l'alerte :
       - `Stop-Service W32Time`
     - Attendre ~2 minutes et vérifier que le service reste DOWN (le restart échoue)
     - Remettre la règle :
       - `Remove-NetFirewallRule -DisplayName "SSH-BLOCK"`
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
