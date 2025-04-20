 # Analyse de sécurité

## Identification des biens à protéger
- Hôte VPS (OS + Docker)

- **Mail** avec docker-mailserver

- **DNS** avec Bind9

- **Web** avec **Nginx**, **PHP**, et **MariaDB**

- Domaines : **l1-4.ephec-ti.be** (principal) et **mail.l1-4.ephec-ti.be**

- Certificats **TLS** en place
## Schéma réseau  

![image](https://github.com/user-attachments/assets/2c3b5f35-89b3-46d6-ac9b-d6830e1d6aa9)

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

### **Service DNS Bind9**

| #  | Menace                                             | Probabilité         | Impact                                        | Estimation du risque | Contre-mesure                                                                                       |
|----|----------------------------------------------------|---------------------|-----------------------------------------------|----------------------|------------------------------------------------------------------------------------------------------|
| 1  | Spoofing DNS / empoisonnement de cache             | Moyenne/Élevée      | Fort : redirection malveillante des services  | Élevé                | Activation DNSSEC, validation des signatures, refus des réponses non signées                        |
| 2  | Réponses falsifiées/non signées (si DNSSEC défaillant) | Moyenne          | Fort : falsification de données DNS          | Élevé                | Configuration et test rigoureux de DNSSEC, stockage sécurisé des ZSK/KSK                            |
| 3  | Attaque DDoS sur port 53 (amplification UDP)       | Moyenne à Élevée    | Fort : indisponibilité totale du service DNS | Élevé                | Rate limiting, monitoring actif, pare-feu sur UDP 53, ACLs                                           |
| 4  | Requêtes récursives mal filtrées                   | Moyenne             | Moyen à Fort : abus pour attaques externes    | Moyen à Élevé        | Désactiver recursion ou la limiter à l’interne, filtrage IP                                          |
| 5  | Transfert de zones non contrôlé                    | Faible              | Moyen : fuite de données internes DNS         | Moyen                | Refuser tout transfert sauf vers des serveurs autorisés, ACLs                                       |
| 6  | Vulnérabilités logicielles (CVE Bind9)             | Moyenne             | Fort : exploitation à distance                | Élevé                | Mises à jour régulières, scans de vulnérabilités (Trivy, Lynis), veille CVE                         |
| 7  | Mauvaise configuration manuelle                    | Moyenne             | Moyen à Fort selon l'erreur                   | Moyen à Élevé        | Revue de config mensuelle, documentation à jour, tests réguliers                                    |



