# Configuration des alertes Telegram dans LibreNMS

## 1. Créer le transport Telegram

Aller dans **Alerts → Alert Transports** puis cliquer sur **Create alert transport**.

Remplir les champs suivants :

| Champ | Valeur |
|---------|---------|
| Transport name | `telegram` |
| Transport type | `Telegram` |
| Chat ID | ID du groupe Telegram |
| Token | Token du bot Telegram |
| Format | `HTML` |

Cliquer sur **Save**.

---

## 2. Créer un Transport Group

Sur la même page, cliquer sur **Create transport group**.

| Champ | Valeur |
|---------|---------|
| Group name | `Telegram` |
| Members | Sélectionner le transport `telegram` créé précédemment |

Cliquer sur **Save**.

---

## 3. Créer un Alert Template

Aller dans **Alerts → Alert Templates** puis cliquer sur **Create alert template**.

| Champ | Valeur |
|---------|---------|
| Template name | `Default Alert Template` |
| Attach template to rules | Sélectionner toutes les règles |
| Alert title | ⚠️ Interruption de service |

Dans le corps du template :

```blade
@if ($alert->state == 1)
⚠️ Interruption de service détectée.
Un service est actuellement indisponible.
Nos équipes sont informées et travaillent à la résolution.
@else
✅ Service rétabli.
Le service est de nouveau disponible.
Merci de votre patience.
@endif
```

Cliquer sur **Update template**.

---

## 4. Lier les transports aux règles d'alerte via SQL

### Pourquoi via SQL ?

Dans cette version de LibreNMS, le menu **Operation** dans les règles d'alerte ne charge pas les **Transport Groups** via l'interface graphique. La liaison doit donc être faite directement en base de données.

### Architecture utilisée

```text
alert_rules
    └── alert_operation_id
            └── alert_operations
                    └── alert_operation_segments
                            └── alert_operation_transport_map
                                    └── transport_group (Telegram)
```

### Script SQL

Exécuter le script suivant :

```sql
sudo mysql -u root librenms <<EOF

-- 1. Créer l'opération
INSERT INTO alert_operations (name, notifications_suppressed)
VALUES ('Telegram', 0);
SET @op_id = LAST_INSERT_ID();

-- 2. Créer un segment pour la phase "problem"
INSERT INTO alert_operation_segments
  (alert_operation_id, position, operation_phase, escalation_step_from,
   escalation_step_to, start_in_seconds, step_duration_seconds)
VALUES
  (@op_id, 0, 'problem', 1, NULL, 0, 0);
SET @seg_id = LAST_INSERT_ID();

-- 3. Lier le transport group Telegram au segment
INSERT INTO alert_operation_transport_map (
    segment_id,
    transport_or_group_id,
    target_type
)
VALUES (
    @seg_id,
    1,
    'group'
);

-- 4. Lier toutes les règles d'alerte à cette opération
UPDATE alert_rules
SET alert_operation_id = @op_id;

EOF
```

---

## 5. Vérification

Tester en redémarrant un équipement monitoré :

```bash
sudo reboot
```

Vérifier ensuite :

1. Dans **Alerts → Alert Logs**, que l'alerte apparaît.
2. Sur Telegram, que le message est bien reçu.

---

## Résultat attendu

### En cas d'incident

```text
⚠️ Interruption de service détectée.
Un service est actuellement indisponible.
Nos équipes sont informées et travaillent à la résolution.
```

### Après rétablissement

```text
✅ Service rétabli.
Le service est de nouveau disponible.
Merci de votre patience.
```

### Voir en logs les alertes 

En base de données :
```
bash sudo mysql -u root librenms -e "SELECT al.time_logged, ar.name, al.state, al.device_id FROM alert_log al JOIN alert_rules ar ON al.rule_id = ar.id ORDER BY al.time_logged DESC LIMIT 20;"
```


GIVEN — État initial à vérifier
Sur le serveur, vérifie qu'aucune alerte n'est active :
```
sudo mysql -u root librenms -e "SELECT rule_id, device_id, state FROM alerts WHERE state=1;"
sudo mysql -u root librenms -e "SELECT ar.name as rule, d.hostname, d.sysName, al.state FROM alerts al JOIN devices d ON al.device_id = d.device_id JOIN alert_rules ar ON al.rule_id = ar.id WHERE al.state=1;"
```
Doit retourner vide.
Sur Telegram — vérifie visuellement qu'aucun message récent n'est présent dans le groupe.

WHEN — Déclencher l'alerte sur le client
Connecte-toi sur le client Linux en admin et bloque ICMP pour simuler un device down :
```
sudo iptables -A INPUT -p icmp -j DROP
sudo iptables -A OUTPUT -p icmp -j DROP
```

THEN — Vérifier que le serveur détecte et notifie
Attends 5-10 minutes que le poller détecte, ou force un poll immédiat :
```
sudo su - librenms -s /bin/bash -c "lnms device:poll <device_id>"
```
```
sudo mysql -u root librenms -e "SELECT device_id, hostname, sysName FROM devices;"
```

Vérifie que l'alerte est levée sur le serveur :
```
sudo mysql -u root librenms -e "
SELECT al.time_logged, ar.name, al.state, d.hostname 
FROM alert_log al 
JOIN alert_rules ar ON al.rule_id = ar.id 
JOIN devices d ON al.device_id = d.device_id
ORDER BY al.time_logged DESC LIMIT 5;"
```
Vérifie dans Alerts → Alert Logs dans l'interface.
Vérifie que le message est arrivé sur Telegram.


CLEANUP — Remettre en état normal
Supprimer les règles iptables
```
sudo iptables -D INPUT -p icmp -j DROP
sudo iptables -D OUTPUT -p icmp -j DROP
```

# Vérification

Logs mentionnant les transactions entre client et serveur : 
```
sudo mysql -u root librenms -e "
SELECT al.id, ar.name, d.hostname, al.state, al.time_logged 
FROM alert_log al 
JOIN alert_rules ar ON al.rule_id = ar.id 
JOIN devices d ON al.device_id = d.device_id 
ORDER BY al.time_logged DESC LIMIT 20;"
```

Erreur après blocage du pare-feu — visible en base via le statut du device : 
```
sudo mysql -u root librenms -e "SELECT hostname, status, status_reason, last_polled FROM devices;"
```

Service de récupération arrêté — visible via last_polled
Avant arrêt du cron : 
```
sudo mysql -u root librenms -e "SELECT hostname, last_polled FROM devices;"
```
```
sudo systemctl stop cron

sudo systemctl status cron

sudo systemctl start cron
```
Après avoir arrêté cron et attendu quelques minutes, relancer la même requête
last_polled ne doit plus évoluer


1. Métriques de latence réseau persistées dans device_stats
```
sudo mysql -u root librenms -e "SELECT device_id, ping_rtt_last, ping_loss_last, ping_last_timestamp FROM device_stats WHERE device_id=1;"
```
Montre que chaque ping est enregistré avec son timestamp.

2. Processeurs détectés et persistés dans processors
```
sudo mysql -u root librenms -e "SELECT processor_id, processor_descr, processor_usage FROM processors WHERE device_id=1;"
```
Montre que le matériel détecté via SNMP reste enregistré en base.

3. Historique des alertes persisté dans alert_log
```
sudo mysql -u root librenms -e "SELECT id, rule_id, device_id, state, time_logged FROM alert_log WHERE device_id=1 ORDER BY time_logged DESC LIMIT 10;"
```
Montre que chaque déclenchement/résolution d'alerte garde une trace horodatée, même après redémarrage du serveur.

4. Configuration des alertes persistée dans plusieurs tables
```
sudo mysql -u root librenms -e "SELECT * FROM alert_transports;"
sudo mysql -u root librenms -e "SELECT * FROM alert_transport_groups;"
```
Montre que la config Telegram (token, chat ID, groupe) survit aux redémarrages car stockée en base et non en mémoire.

Pour démontrer concrètement que ça persiste après un redémarrage :
```
sudo systemctl restart mariadb
sudo mysql -u root librenms -e "SELECT * FROM processors WHERE device_id=1;"
```
Les données sont toujours là après le restart — preuve que c'est bien stocké sur disque et pas en mémoire.





