## Scénario (Redémarrage d'un service à distance)

### A faire sur le serveur :
- Sur le serveur générer un clé SSH :
  - ssh-keygen -t ed25519 -f ~/.ssh/librenms_restart -N ""
- Copier la clé SSH vers le client :
  - ssh-copy-id -i ~/.ssh/librenms_restart.pub cpnv@10.229.37.251
- Création d'un script pour redémarrer le service :
  - sudo nano /opt/librenms/scripts/restart_ntp_client.sh avec comme contenu :
    - `#!/bin/bash
ssh -i /home/cpnv/.ssh/librenms_restart \
    -o StrictHostKeyChecking=no \
    cpnv@10.229.37.251 "sudo systemctl restart ntpsec && echo 'Service restarted OK'"`
- Rendre le script exécutable :
  -  sudo chmod +x /opt/librenms/scripts/restart_ntp_client.sh
  -  sudo chown librenms:librenms /opt/librenms/scripts/restart_ntp_client.sh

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
- NTP Service check 
- Remote Host : 10.229.37.251
- Parameters : -w 0.5 -c 1

### Test d'arrêt de service 