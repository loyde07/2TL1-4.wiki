 # Analyse de sécurité

## Identification des biens à protéger

### Biens matériels **Hôte VPS (OS + Docker)**
- Le vps (54.36.182.207)
- Le système d'exploitation Linux avec l'accès SSH(authentification par clé privé) 

### Conteneurs Docker
- **Mail** avec docker-mailserver, le serveur de messagerie
- **DNS** avec Bind9, serveur DNS
- **Web** avec
  - **Nginx**, serveur http(s)
  - **PHP**, application du serveur
  - **MariaDB**, base de donnée

### les services exposés
- serveur **DNS**
  Permet de résoudre des noms pour `l1-4.ephec-ti.be` et ses sous domaine et la publication des zones publique 
  dns
- serveur **mail**
  pour l'envoie et la réception de mail et gère les boites mail utilisateur

- serveru web (nginx,php,mariadb)
  accès aux pages via http(s), traite les données coté serveur avec php et stocke les données grace à mariaDB

### Biens immatériels
- nom de domaine pricipale: **l1-4.ephec-ti.be** 
- sous domaines :  **www.l1-4.ephec-ti.be** et **mail.l1-4.ephec-ti.be**
- Certificats **TLS** en place
- réputation et l'image:  on sera alors considéré comme de mauvais élèves ne sachant pas sécuriser notre vps et seulement bon à se faire hacker :(

## Schéma réseau  

Le shéma réalisé illustre l'architecture réseau et les service mit en place des tps 3 à 7 (VPS, DNS, WEB, et MAIL) déployé sur le vps avec l'ip `54.36.182.207`. Les services sont conteneurisé et disposent chacun d'un sous réseau dédié.

![Shéma Reseau drawio (3)](https://github.com/user-attachments/assets/66bee318-93aa-4ecd-a2e0-ffc31e340fb1)

### Reseau utilisés 

- bind9_default (vert) : 172.21.0.0/16 – utilisé uniquement par le conteneur DNS.
- mailserver_default (bleu) : 172.19.0.0/16 – utilisé par le serveur mail.
- nginx_dmz_net (orange) : 172.20.0.0/16 – utilisé pour les services Web (NGINX, PHP).
- nginx_db_net (violet) : 172.22.0.0/16 – utilisé pour les services Web (MARIADB, PHP).
- bridge (Docker par défaut) : 172.17.0.0/16 – il est là, c'est le réseau par defaut donné au service qui n'en n'ont pas
- host (public) : l'adresse IP publique du VPS, utilisée pour exposer les services externes via le firewall.

### Flux Réseau

#### Flux Réseau externe (internet vers les services)
Les grosses flèches (vert/bleu/orange) représentent les flux provenant de l'internet vers les services exposés sur le vps.

- Web (NGINX) : les ports TCP 80 (HTTP) et 443 (HTTPS) sont exposés publiquement via 54.36.182.207, redirigeant vers le conteneur NGINX (172.20.0.8) en DMZ.

- Mail (Postfix/Dovecot) : les ports 25, 465, 587 (SMTP), et 143, 993 (IMAP) sont redirigés vers le conteneur mailserver (172.19.0.2).

- DNS (bind9) : le port 53 en TCP et UDP est publié, redirigeant vers le conteneur bind9 (172.21.0.2).
 
#### Flux Réseau interne (entre conteneur)

Les flèches noires représentent les flux autorisés entre conteneurs dans les différents sous-réseaux :

- Le conteneur NGINX communique avec PHP sur le port 9000.

- PHP interagit avec la base de données MariaDB via le port 3306.


### Firewall
Le firewall à l'entrée du VPS filtre les connexion entrante, et n'autorise que les ports nécessaires:
- Ports Web : 80, 443

- Ports Mail : 25, 465, 587, 993, 143

- Port DNS : 53 (TCP/UDP)

Toute tentative de connexion sur d'autres ports est rejetée
## Tableau des risques :


### **– Hôte VPS et système d’exploitation**

| #  | Menace                                                                                       | Probabilité | Impact                                                       | Estimation du risque | Contre-mesure                                                                                           |
|----|----------------------------------------------------------------------------------------------|-------------|--------------------------------------------------------------|-----------------------|----------------------------------------------------------------------------------------------------------|
| 1  | Compromission par mot de passe SSH faible ou deviné                                          | Élevée      | Fort (prise de contrôle totale du serveur)                   | Élevé                 | Désactivation de l’authentification par mot de passe, utilisation des clés SSH uniquement                |
| 2  | Attaques brute-force sur le port SSH                                                         | Élevée      | Moyen (charge serveur, possible intrusion si non protégé)    | Élevé                 | Mise en place de Fail2Ban, changement du port SSH, bannissement IP                                        |
| 3  | Exploitation de vulnérabilités de l’OS ou des services en écoute                            | Moyenne     | Fort (élévation de privilèges, contrôle total)               | Élevé                 | Mises à jour régulières (`apt update && apt upgrade`), suppression des services inutiles                |
| 4  | Connexion root en SSH autorisée                                                              | Moyenne     | Fort                                                         | Élevé                 | Création d’un utilisateur non-root, désactivation de SSH pour root (`PermitRootLogin no`)               |
| 5  | Mauvaise configuration du pare-feu (ports ouverts non nécessaires)                          | Moyenne     | Moyen                                                        | Moyen                 | Configuration stricte via `iptables` ou `ufw`, test avec `nmap`, suppression des services superflus      |
| 6  | Accès non autorisé aux conteneurs Docker                                                     | Faible      | Moyen                                                        | Faible                | Gestion des permissions (utilisateur dans le groupe `docker`), éviter l'exposition inutile des services  |
| 7  | Attaques DoS sur les ports ouverts                                                           | Faible      | Moyen                                                        | Faible                | Limitation du nombre de connexions, filtrage IP, utilisation de Fail2Ban                                |
| 8  | Perte de contrôle en cas d’arrêt du VPS sans sauvegarde                                     | Moyenne     | Fort (perte de services déployés)                            | Élevé                 | Mise en place de sauvegardes régulières (base de données, config, volumes Docker)                       |
| 9  | Intrusion via services non surveillés ou journaux non consultés                             | Moyenne     | Moyen                                                        | Moyen                 | Activation de la journalisation (`journalctl`, `rsyslog`), surveillance régulière des logs              |
| 10 | Montage de volumes Docker donnant un accès en écriture à des fichiers sensibles de l’hôte (ex: /etc, /var) | Moyenne | Moyen à Fort : possibilité de modifier des fichiers système, compromettre la machine hôte | Élevé | Monter uniquement les répertoires strictement nécessaires, avec option lecture seule , et éviter tout montage de répertoire système critique | 

### Validation des contre-mesures **Hôte VPS et OS**
- [x] **Authentification SSH par clé uniquement** : Testée via tentative de connexion avec mot de passe (rejetée).  
- [x] **Fail2Ban actif** : Vérifié via `fail2ban-client status sshd`.  
- [x] **Mises à jour automatiques** : Configurées avec `unattended-upgrades`.  
- [x] **Pare-feu (UFW)** : Testé avec `nmap` (seuls les ports nécessaires sont ouverts).  



### **Service DNS Bind9**

| #  | Menace                                             | Probabilité         | Impact                                        | Estimation du risque | Contre-mesure                                                                                       |
|----|----------------------------------------------------|---------------------|-----------------------------------------------|----------------------|------------------------------------------------------------------------------------------------------|
| 1  | Spoofing DNS / empoisonnement de cache             | Moyenne/Élevée      | Fort : redirection malveillante des services  | Élevé                | Activation DNSSEC, validation des signatures, refus des réponses non signées                        |
| 2  | Réponses falsifiées/non signées (si DNSSEC défaillant) | Moyenne          | Fort : falsification de données DNS          | Élevé                | Configuration et test rigoureux de DNSSEC, stockage sécurisé des ZSK/KSK                            |
| 3  | Attaque DDoS sur port 53 (amplification UDP)       | Moyenne/Élevée    | Fort : indisponibilité totale du service DNS | Élevé                | Rate limiting, monitoring actif, pare-feu sur UDP 53, ACLs                                           |
| 4  | Requêtes récursives mal filtrées                   | Moyenne             | Moyen/Fort : abus pour attaques externes    | Moyen à Élevé        | Désactiver recursion ou la limiter à l’interne, filtrage IP                                          |
| 5  | Transfert de zones non contrôlé                    | Faible              | Moyen : fuite de données internes DNS         | Moyen                | Refuser tout transfert sauf vers des serveurs autorisés, ACLs                                       |
| 6  | Vulnérabilités logicielles (CVE Bind9)             | Moyenne             | Fort : exploitation à distance                | Élevé                | Mises à jour régulières, scans de vulnérabilités (Trivy, Lynis), veille CVE                         |
| 7  | Exposition publique non nécessaire du service DNS  | Faible | Moyen : exploration ou attaque du service DNS | Faible à Moyen | Restreindre les accès au port 53 aux IP autorisées (iptables, UFW), pas de récursivité publique |
| 8 | Horloge système non synchronisée, entraînant un décalage temporel affectant la validation des signatures DNSSEC | Faible | Moyen : les signatures DNSSEC peuvent être vues comme expirées ou non valides, empêchant la résolution DNS sécurisée | Moyen | Activer la synchronisation NTP automatique avec `systemd-timesyncd` ou `ntpd`, vérifier régulièrement le bon fonctionnement du service |
| 9 | Présence d’enregistrements DNS obsolètes ou internes non filtrés (ex. : IP privées, noms de machines de test) | Moyenne | Moyen : fuite d’informations sur l’infrastructure interne, pouvant être utilisées pour une reconnaissance préalable | Moyen à Élevé | Mettre en place un audit régulier des fichiers de zone, supprimer les enregistrements inutiles ou internes, valider les zones avant publication |

### Validation des contre-mesures **DNS (Bind9)**
- [x] **DNSSEC validé** : Testé via `dig +dnssec l1-4.ephec-ti.be`.  
- [x] **Récursivité désactivée** : Confirmé via `named-checkconf`.  
- [x] **Rate limiting activé** : Vérifié dans `/etc/bind/named.conf.options`.  


## **Web** avec **Nginx**, **PHP**, et **MariaDB**


| #  | Menace                                                            | Probabilité | Impact                                      | Estimation du risque |
|----|-------------------------------------------------------------------|-------------|---------------------------------------------|-----------------------|
| 1  | Attaque réseau sur les services exposés                          | Élevée      | Compromission du serveur et des données     | Élevé                |
| 2  | Perte ou interception de données non chiffrées                   | Modérée     | Fuite de données sensibles (utilisateur, DB) | Modéré               |
| 3  | Failles logicielles (Nginx, PHP, MariaDB, dépendances)           | Modérée     | Exploitation à distance (RCE, fuites, etc.) | Modéré               |
| 4  | Injection SQL                                                    | Faible      | Accès non autorisé à la base de données     | Faible               |
| 5  | Configuration ou conception non sécurisée                        | Faible      | Ouverture de failles ou d'accès non prévu   | Faible               |

---

###  Détails des menaces et mesures de sécurité

**1. Attaque réseau sur les services ouverts**

Des attaquants peuvent scanner et cibler directement les ports ouverts du serveur (SSH, HTTP, base de données...). Cela peut mener à une prise de contrôle du serveur ou à un accès non autorisé aux données.

**Mesures de protection :**
- Changer le port SSH pour éviter les attaques automatiques.
- N'autoriser que l'accès par **clé SSH** (désactiver les mots de passe).
- Mettre en place un **pare-feu** pour ne laisser ouverts que les ports nécessaires.
- Installer **Fail2Ban** pour bloquer les adresses IP suspectes.
- Utiliser des **réseaux Docker internes** pour PHP et MariaDB afin de ne pas les exposer à Internet.
- Limiter les droits des utilisateurs (principe du moindre privilège).
- Activer **HTTPS** avec un certificat Let's Encrypt, renouvelé automatiquement avec **Certbot**.
- Configurer les **logs** pour suivre les connexions et les comportements anormaux.
- Utiliser des fichiers `.env` (non publiés) pour stocker les informations sensibles comme les mots de passe ou les clés API.

---

**2. Données non chiffrées interceptées pendant les échanges**

Si les échanges entre le client et le serveur ne sont pas chiffrés, un attaquant peut facilement lire les informations (mots de passe, contenus sensibles).

**Mesures de protection :**
- Forcer l’usage de **HTTPS** partout sur le site.
- Utiliser **Certbot** pour gérer automatiquement le renouvellement du certificat SSL.
- Ne jamais configurer un serveur mail en **open relay**.
- Si des mails sensibles sont envoyés, les chiffrer avec **PGP**.
- Ne jamais exposer des fichiers contenant des mots de passe ou des clés dans un dépôt public.
- Renforcer la configuration du serveur avec des bonnes pratiques de **hardening**.

---

**3. Logiciels non mis à jour**

Des versions obsolètes de PHP, MariaDB ou Nginx peuvent contenir des failles de sécurité connues.

**Mesures de protection :**
- Mettre à jour **régulièrement** tous les composants (PHP, Nginx, MariaDB, dépendances…).
- Reconstruire les images Docker quand des mises à jour sont disponibles.
- Suivre les annonces de sécurité (bulletins, CVE).
- Toujours utiliser des versions **stables et maintenues**.
- Configurer les **en-têtes HTTP de sécurité** comme `Content-Security-Policy`, `X-Frame-Options`, etc.

---

** 4. Injections SQL**

Un champ de formulaire mal protégé peut permettre d'injecter du code SQL pour lire ou modifier les données dans la base.

**Mesures de protection :**
- Toujours **valider** et **filtrer** les données envoyées par les utilisateurs.
- Utiliser des **requêtes préparées** ou des outils sécurisés comme les ORM.
- Créer un utilisateur de base de données avec uniquement les permissions nécessaires.
- Garder MariaDB dans un **réseau privé Docker**, non accessible depuis l’extérieur.
- Tester l’application avec des outils comme **SQLMap** pour détecter les failles.

---

**5. Paramétrage ou conception mal sécurisée**

Une mauvaise configuration du serveur ou du code peut exposer des ports inutiles, activer des fonctions sensibles ou rendre l’application plus vulnérable.

**Mesures de protection :**
- Vérifier chaque changement avant de le déployer (audit interne).
- Limiter les droits des utilisateurs et services à ce qui est strictement nécessaire.
- Désactiver les fonctions PHP non utilisées dans le fichier `php.ini`.
- Ne jamais exposer des interfaces comme **phpMyAdmin** sans restriction.
- Activer les journaux (logs) et surveiller les activités suspectes.
- Réaliser régulièrement des **tests d’intrusion** pour détecter les failles.

### Validation des contre-mesures **Web (Nginx/PHP/MariaDB)**
- [x] **HTTPS forcé** : Testé via `curl -I http://l1-4.ephec-ti.be` (redirection vers HTTPS).  
- [x] **Injection SQL bloquée** : Testé avec requêtes malveillantes (erreur 500 retournée).  
- [x] **Réseaux Docker isolés** : Confirmé via `docker network inspect`.  



##  **Mail** avec docker-mailserver



| #  | Menace                                                           | Probabilité | Impact                                       | Estimation du risque |
|----|------------------------------------------------------------------|-------------|----------------------------------------------|----------------------|
| 1  | Utilisation du serveur comme relais de spam                     | Élevée      | Blacklistage du domaine, réputation dégradée | Élevé                |
| 2  | Compromission d'un compte utilisateur                            | Modérée     | Envoi de spam, accès non autorisé            | Modéré               |
| 3  | Failles logicielles dans les composants du serveur mail         | Modérée     | Exploitation de vulnérabilités connues       | Modéré               |
| 4  | Perte de données (pannes, erreurs humaines)                     | Faible      | Perte d'e-mails, interruption de service     | Modéré               |
| 5  | Attaques par déni de service (DoS/DDoS) ciblant les services mail | Faible    | Indisponibilité du service                   | Modéré               |




### Détail des menaces et contre-mesures
**1. Utilisation du serveur comme relais de spam**
**Description :** Un serveur mal configuré peut être exploité pour envoyer des e-mails non sollicités, entraînant le blacklistage du domaine et une dégradation de sa réputation.

****Contre-mesures :

* Configurer correctement les enregistrements DNS : SPF, DKIM et DMARC.

* Activer des outils de filtrage tels que SpamAssassin et Rspamd.

* Surveiller régulièrement la file d'attente des e-mails pour détecter toute activité suspecte.

* Limiter le nombre d'e-mails envoyés par heure pour chaque utilisateur.

* Mettre en place des politiques de mot de passe robustes et des mécanismes de verrouillage après plusieurs tentatives échouées.

**2. Compromission d'un compte utilisateur**
**Description :** Des identifiants faibles ou divulgués peuvent permettre à des attaquants d'accéder au serveur et d'envoyer des e-mails frauduleux.

**Contre-mesures :**

* Imposer des mots de passe complexes et des changements réguliers.

* Activer l'authentification à deux facteurs (2FA) si possible.

* Utiliser Fail2Ban pour bloquer les adresses IP après plusieurs tentatives de connexion échouées.

* Former les utilisateurs à reconnaître les tentatives de phishing et à ne pas partager leurs identifiants.

**3. Failles logicielles dans les composants du serveur mail**
**Description :** Des vulnérabilités dans des logiciels tels que Postfix, Dovecot ou ClamAV peuvent être exploitées si les mises à jour ne sont pas appliquées.

**Contre-mesures :**

* Mettre à jour régulièrement tous les composants du serveur mail.

* Utiliser des images Docker officielles et maintenues à jour.

* Surveiller les bulletins de sécurité pour être informé des nouvelles vulnérabilités.

* Limiter les privilèges des processus pour réduire l'impact potentiel d'une exploitation.

4. Perte de données (pannes, erreurs humaines)
**Description :** Des défaillances matérielles ou des erreurs de manipulation peuvent entraîner la perte d'e-mails importants.

**Contre-mesures :**

* Mettre en place des sauvegardes régulières des données et des configurations.

* Tester périodiquement la restauration des sauvegardes pour s'assurer de leur fiabilité.

* Utiliser des systèmes de fichiers résilients et surveiller l'état du matériel.

* Documenter les procédures de maintenance et former le personnel pour éviter les erreurs.

**5. Attaques par déni de service (DoS/DDoS) ciblant les services mail**
**Description :** Des attaques visant à saturer les ressources du serveur peuvent rendre le service de messagerie indisponible.

**Contre-mesures :**

* Mettre en place des pare-feux pour filtrer le trafic indésirable.

* Utiliser des services de protection contre les DDoS proposés par des fournisseurs tiers.

* Limiter le nombre de connexions simultanées et surveiller l'utilisation des ressources.

* Configurer des alertes pour détecter rapidement les anomalies de trafic.

### Validation des contre-mesures **Mail (Docker-Mailserver)**
- [x] **SPF/DKIM/DMARC** : Validés via outils en ligne (ex : MXToolbox).  
- [x] **Open Relay désactivé** : Testé via `telnet` (refus des e-mails externes).  


---

## Risques résiduels
| Catégorie          | Risque résiduel                                                                 | Justification                                                                 |
|---------------------|---------------------------------------------------------------------------------|-------------------------------------------------------------------------------|
| **Hôte VPS**        | Attaque zero-day sur Linux/Docker                                               | Mises à jour retardées possibles (fenêtre de vulnérabilité).                 |
| **DNS**             | DDoS prolongé sur le port 53                                                   | Faible bande passante du VPS (risque d’indisponibilité).                     |
| **Web**             | Faille dans une dépendance PHP non patchée                                      | Audit manuel nécessaire pour les librairies tierces.                         |
| **Mail**            | Compromission via phishing d’un utilisateur                                    | Sensibilisation des utilisateurs nécessaire (non technique).                 |

---

## Maintenance et mise à jour
### **Plan de maintenance**
- **Mensuel** :  
  - Mise à jour des paquets (`apt update && apt upgrade`).  
  - Rotation des logs et vérification de l’espace disque.  
- **Trimestriel** :  
  - Audit des règles de pare-feu et des ACLs.  
  - Test de restauration des sauvegardes.  

### **Surveillance**
- **Outils** :  
  - `Prometheus` + `Grafana` pour les métriques système.  
  - `Logwatch` pour l’analyse des logs.  
- **Alertes** :  
  - Envoi d’e-mails en cas de :  
    - Tentative de connexion SSH répétée.  
    - Charge CPU > 90% pendant 5 min.  

---

## Procédure en cas d’attaque
1. **Identification** :  
   - Isoler le service concerné (ex : désactiver un conteneur via `docker stop`).  
   - Capturer les logs pertinents (`journalctl -u service_name`).  

2. **Containement** :  
   - Bloquer les IPs attaquantes via `iptables`.  
   - Révoquer les accès compromis (ex : clés SSH).  

3. **Restauration** :  
   - Si nécessaire, restaurer depuis sauvegarde (`docker-compose up -d` + import DB).  

4. **Post-mortem** :  
   - Documenter l’attaque et les correctifs appliqués.  

---

## RPO (Recovery Point Objective) / RTO (Recovery Time Objective)
| Service       | RPO (Perte max. de données) | RTO (Temps de rétablissement) | Méthode de sauvegarde                          |
|---------------|-----------------------------|-------------------------------|------------------------------------------------|
| **Hôte VPS**  | 24h                         | 2h                            | Snapshots automatiques (fournisseur VPS).      |
| **DNS**       | 1h                          | 30 min                        | Backup des fichiers de zone (`/etc/bind`).     |
| **Web**       | 15 min                      | 1h                            | Dumps MariaDB + volumes Docker (`rsync`).      |
| **Mail**      | 1h                          | 2h                            | Sauvegarde incrémentale (`borgbackup`).        |

---

Les sources ( **Web (Nginx, PHP, MariaDB)** et **Mail (Docker Mailserver)** )
   -https://www.reddit.com
  - [OWASP Docker Security](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html)  
  - [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks/) pour Linux et Docker.
  - Reformulation assistée :  
  Utilisation d’un outil d’intelligence artificielle pour structurer, clarifier et améliorer la rédaction *(Web & Mail)*
```