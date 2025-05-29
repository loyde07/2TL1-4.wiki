
## 2. Mise à jour du serveur

Nous allons sécuriser les serveurs impliqués dans notre service web en appliquant des mesures de "hardening" pour réduire la surface d'attaque. Cela inclut la mise à jour régulière des logiciels, la suppression des services inutiles, la gestion stricte des ports ouverts et l'implémentation de protections comme les firewalls et Fail2Ban. Cette  sécurisation se fera à plusieurs niveaux dont les suivant: 

- Sécurisation du vps :

Pour garantir que le serveur est à jour, nous effectuons une mise à jour complète du système avec la commande suivante :

```
sudo apt update && sudo apt upgrade -y
```
Désactivation des services inutiles : 

Tout d'abord, on va identifier les services actifs. 
Pour afficher les services en cours d'exécution afin d'identifier ceux qui ne sont pas nécessaire, on utilise la commande :

```
systemctl list-units --type=service --state=running
```
![Capture d'écran 2025-04-03 153616](https://github.com/user-attachments/assets/3e357ed5-b5e6-4e16-a59c-e0b6545df419)

Si un service est jugé inutile, on peut l’arrêter avec la commande :

```
sudo systemctl stop <nom_du_service>
```
Ca évite de laisser le service actifs qui pourrait être une faille de sécurité

- Vérification des ports ouverts

Seuls les ports strictement nécessaires doivent être ouverts. Nous pouvons lister les ports actuellement en écoute avec : 

```
netstat -nltpu
```
Pour stopper les ports que l'on juge pas nécessaire, on peut utiliser le firewalls (que l'on explique ci-dessous) via cette commande : 

```
sudo ufw deny <numéro du port>/tcp
```
- Installation et configuration des outils de protection

Pour renforcer la sécurité, nous utilisons deux protections supplémentaires :

firewalls : pour bloquer les connexions non autorisées.

Fail2Ban pour protéger contre les attaques par force brute donc bloque et détecte les tentatives de connexion non autorisée 

Activation de firewalls : 
```
sudo ufw enable
```
Installation et activation de Fail2Ban

```
sudo apt install fail2ban -y
sudo systemctl enable fail2ban --now
```

Vérification du bon fonctionnement de Fail2Ban

```
sudo systemctl status fail2ban
```

![Capture d'écran 2025-04-03 223121](https://github.com/user-attachments/assets/21519b7a-f7f1-4c60-9c7a-44a7f0387930)

Pour afficher les services protégés par Fail2Ban, on utilise la commande:
```
sudo fail2ban-client status
``` 

![Capture d'écran 2025-04-03 224451](https://github.com/user-attachments/assets/adf88ba7-7cd0-430c-aa8b-247a2436efec)

Et si l'on veut voir l'état du jail donc en occurrence ici sshd plus en détails on peut faire cette commande : 
```
sudo fail2ban-client status sshd
``` 
(donc dans notre cas permet les tentatives de connexion ssh) 

![Capture d'écran 2025-04-03 224859](https://github.com/user-attachments/assets/46d44183-235f-4379-a305-dd9911b30857)

**Petites explications des résultats**: 

**Partie filter :**

* Currently failed: 2=> donc deux tentatives de connexion ont échoué récemment 
* Total failed: 9661 => Depuis que le service fonctionne, il y eu  9661 tentatives de connexion ratées.

**Partie Action :** 

* Currently banned: 1 => Actuellement, 1 adresse IP est bloquée 
* Total banned: 1465 => Depuis le début, Fail2Ban a bloqué 1465 adresses IP
* Banned IP list: <IP> => C’est la liste des IP bloquées en ce moment

==> On peut voir que fail2ban fonctionne bien et surveille vie les connexions SSH 

### **Mise à jour de Docker : **

- Sécurisation de Docker

C'est important d'utiliser une version récente de Docker pour bénéficier des derniers correctifs de sécurité.

Vérification de la version installée
```
docker -v 
```
Si une mise à jour de docker est nécessaire on va utiliser cette commande : 
```
sudo apt install docker-ce docker-ce-cli containerd.io
```
- Sécurisation des images Docker

Les images utilisées doivent être maintenues à jour et être vérifiées pour éviter d'utiliser des versions vulnérables du coup on va les lister pour justement le vérifier.

Vérification des images disponibles sur le VPS

```
docker images
```
Vérification des ports exposés par les conteneurs en cours d'exécution via cette commande : 
```
docker ps --format "table {{.ID}}\t{{.Image}}\t{{.Ports}}"
```

# 3. Sécurisation des données

## 3.1. Isolation de la base de données

Nous allons créer deux réseaux Docker dans le fichier docker-compose.yml :

dmz_net → Contiendra Nginx

db_net → Contiendra PHP et la DB

Cela permet de s'assurer que nginx n'a pas accès direct à la base de données.

### Explication des modifications :

* Réseau dmz_net : Ce réseau est dédié au service nginx et php, permettant une communication entre eux, mais isolant mariadb.
* Réseau db_net : Ce réseau est dédié uniquement à mariadb et php, permettant à php d'accéder à la base de données tout en maintenant nginx isolé.
* Réseau isolé : La séparation des réseaux dmz_net et db_net garantit que nginx n'a pas de communication directe avec mariadb, même si un pirate compromettait le serveur web.
![Capture d'écran 2025-04-03 234247](https://github.com/user-attachments/assets/69367bf6-570a-4473-a6f8-f88c8deefcb2)
![Capture d'écran 2025-04-03 234333](https://github.com/user-attachments/assets/ba62f8f8-0b67-4f00-950f-0bcfd288169e)
![Capture d'écran 2025-04-03 234348](https://github.com/user-attachments/assets/a2cb692b-d053-429c-a15a-87f228de04e0)


### Procédure de test de connectivité :

![Capture d'écran 2025-04-04 010401](https://github.com/user-attachments/assets/88204ca2-d10b-41ce-b4b7-17ec932981f7)

- La connectivité entre nginx et php (le ping réussit) :
commande : 

```
sudo docker exec -it nginx_nginx_1 ping nginx_php_1
```

![Capture d'écran 2025-04-04 010145](https://github.com/user-attachments/assets/79159ef9-5847-4c78-9dab-71e539a6f836)

- La connectivité entre php et mariadb (le ping réussit) :
commande: 
```
sudo docker exec -it nginx_php_1 ping nginx_mariadb_1
```

![Capture d'écran 2025-04-04 010228](https://github.com/user-attachments/assets/12bddcf4-9cf0-41da-9a8c-8368cf829b7b)

- La non-connectivité entre nginx et mariadb (le ping echoue) : 
commande: 

```
sudo docker exec -it nginx_nginx_1 ping nginx_mariadb_1
```

![Capture d'écran 2025-04-04 010816](https://github.com/user-attachments/assets/692d7e3a-67d8-4544-a9f9-288f4c0f96fa)

Résultat des test de connectivité : 

* nginx peut communiquer avec php

* php peut communiquer avec mariadb

* nginx ne peut pas communiquer directement avec mariadb


## 3.2. Configuration d'un utilisateur non privilégié

- Création de l'utilisateur : 
 ``` 
CREATE USER 'wt-user'@'nginx_php_1' IDENTIFIED BY 'wt-pwd';
GRANT SELECT ON `woodytoys`.* TO 'wt-user'@'nginx_php_1';
 ``` 
=> Ca limite aussi l'utilisateur qu'à des requêtes de lecture uniquement

- Vérification de la création de l'utilisateur : 
 ```
SELECT user, host FROM mysql.user;
 ```

![Capture d'écran 2025-04-04 183055](https://github.com/user-attachments/assets/7522cd0a-242b-4496-a7cc-23e3016cafc2)

- Création  d'un fichier de configuration pour MariaDB  "my-resolve.cnf" afin de désactiver la résolution des noms : 

![Capture d'écran 2025-04-04 184017](https://github.com/user-attachments/assets/48811ab7-b623-4490-911b-1e6175aa5b65)

Ensuite, on va dans le fichier du docker-compose pour lier ce fichier (donc "my-resolve.cnf") de configuration au répertoire des configurations de MariaDB dans le conteneur : 

![Capture d'écran 2025-04-04 184719](https://github.com/user-attachments/assets/4f3dd952-440f-493f-add4-70dc1042239d)

- Ensuite on va stocker les variables d’environnement utilisées tels que  MARIADB_USER=wt-user et MARIADB_PASSWORD=wt-pwd pour l'accès à la base de données dans un fichier ".env". 

Vérification de test : 

redémarrage docker : 

```
sudo docker-compose down
sudo docker-compose up -d
```

On vérifie que la DB s'affiche bien et on voit que l'on peut seulement faire des select car on ne peut pas de "insert into" ou de "delete from" donc la DB n'est que accessible en lecture seule 
![Capture d'écran 2025-04-04 193354](https://github.com/user-attachments/assets/2e239b22-2be8-4a32-9a9f-d87e72796e67)

![Capture d'écran 2025-04-04 193928](https://github.com/user-attachments/assets/56ad417e-2c87-43d9-bd02-98640f938a84)


## 3.3.  Backup de la DB
 
On va ajouter un volume pour stocker les données MariaDB : 

![Capture d'écran 2025-04-04 204536](https://github.com/user-attachments/assets/48cab2de-15a9-44fc-9318-4e84fd43a300)

On va tester le backup de la db avec la commande "mariadb-dump" : 

```
sudo docker exec nginx_mariadb_1 mariadb-dump --all-databases -uroot -p"$MARIADB_ROOT_PASSWORD" > backup.sql
```

Et la commande suivante permet de vérifier la sauvegarde : 

```
sudo docker exec -it nginx_mariadb_1 cat /tmp/backup.sql
```
![Capture d'écran 2025-04-04 203853](https://github.com/user-attachments/assets/87761b86-1485-4ab4-babd-d0c831292796)


## 3.4. Logs de la DB

- Documentez brièvement comment accéder aux logs de la DB. 

Pour accéder aux logs on peut faire la commande suivante : 
```
sudo docker logs [nom du container]
```
Dans notre cas, comme on vérifie les logs générée par MariaDB, ce sera ainsi : 

![Capture d'écran 2025-04-04 205126](https://github.com/user-attachments/assets/97e9885e-1b2f-4598-99c8-ddb2182a29d8)


# 4. Sécurisation des communications avec HTTPS

## 4.1. HTTPS via un certificat auto-signé

### 4.1.1. Génération du certificat auto-signé avec OpenSSL

- Génération de la paire de clés et de la demande de certificat (CSR): 

```
sudo openssl req -nodes -newkey rsa:4096 -keyout certificate/nginx-selfsigned.key -out certificate/nginx-selfsigned.csr
```
![Capture d'écran 2025-04-04 210500](https://github.com/user-attachments/assets/1cf17519-36e0-4ce0-91c9-1bf8df91f650)

Maintenant que l'on a générer le fichier CSR, on va auto-signer le certificat en utilisant la commande suivante:

```
sudo openssl x509 -signkey certificate/nginx-selfsigned.key -in certificate/nginx-selfsigned.csr -req -days 365 -out certificate/nginx-selfsigned.crt
```
![Capture d'écran 2025-04-04 212621](https://github.com/user-attachments/assets/ed425abb-16f6-4136-89e8-47599cf81ab9)

- Affichage du certificat auto-signé :

![Capture d'écran 2025-04-04 213333](https://github.com/user-attachments/assets/f38c6b4f-0bc3-4ea5-87c7-ac076e7be9a2)

{: .question }
>Que pense votre navigateur du certificat utilisé ?  Pourquoi ? Expliquez la problématique qui est ici mise en évidence.  

Le navigateur n'accorde pas de confiance au certificat auto-signé car il n'est pas validé par une autorité de certification reconnue. Cela pose un problème de sécurité, car il ne garantit pas l'authenticité du site. 

### 4.1.2. Configuration de Nginx en HTTPS pour le virtualhost ```www```

- Documentez la configuration en HTTPS de nginx.  Montrez via des screenshots bien choisi qu'elle est fonctionnelle.  

![Capture d'écran 2025-04-04 221539](https://github.com/user-attachments/assets/823b816b-bcdc-4c29-8726-0ca61405f6d5)

Vérification du bon fonctionnement: 

![Capture d'écran 2025-04-04 221422](https://github.com/user-attachments/assets/ff18f824-330c-4c10-a733-97dca8feea36)

## 4.2. Obtention d'un certificat Let's Encrypt pour le site ```www```

Documentez et prouvez la mise en place du certificat let's Encrypt sur vos virtuals hosts.

  

{: .question}
>1. Examinez les logs dans le fichier ```/var/log/letsencrypt/letsencrypt.log```
	
   - **Challenges ACME proposés** : http-01, dns-01, tls-alpn-01
   - **Tokens utilisés** :
       - `blog.l1-4.ephec-ti.be` : `GZvqjvSjffEnbT5aIPKMcK2Z3yoGfm_Kyyur5c90TBQ`
       - `www.l1-4.ephec-ti.be` : `RdlCVy2WUhc0zdf8Q93cOUmoyIvSMFJACMGHE1Dbdac`

   - **Challenge utilisé par Certbot** : http-01 (mode `standalone`)
   - **URL d'accès au token** :
      - `http://blog.l1-4.ephec-ti.be/.well-known/acme-challenge/GZvqjvSjffEnbT5aIPKMcK2Z3yoGfm_Kyyur5c90TBQ`
      - `http://www.l1-4.ephec-ti.be/.well-known/acme-challenge/RdlCVy2WUhc0zdf8Q93cOUmoyIvSMFJACMGHE1Dbdac`
   - **Certificat reçu** : oui ✅
   - **Composition** : 2 parties (`cert.pem`, `chain.pem`) + `fullchain.pem` (les deux concaténés)
   - **Fichiers générés** : `/etc/letsencrypt/live/www.l1-4.ephec-ti.be/`

	
>2. Après l'exécution de Certbot, les changements suivants ont été appliqués à la configuration NGINX :

- Un bloc `server` sur le port 443 a été ajouté pour permettre les connexions HTTPS.
- Les directives suivantes ont été ajoutées :
  - `ssl_certificate` pointant vers le certificat généré (`fullchain.pem`)
  - `ssl_certificate_key` pointant vers la clé privée (`privkey.pem`)


>3. Vérifiez si votre site web possède à présent un certificat signé par Let's Encrypt et s'il est accepté par votre navigateur :

![image](https://github.com/user-attachments/assets/0be78df3-a2ea-4961-8fa2-a7bc2bcd7eb4)

>4. Examinez le certificat reçu avec l'outil OpenSSL, et identifiez les champs indiquant la signature du CA. 
```
  Signature Algorithm: ecdsa-with-SHA384
  Issuer: C = US, O = Let's Encrypt, CN = E6

```
Émetteur (Issuer) : Let's Encrypt R3

Algorithme de signature : sha256WithRSAEncryption

>5. Vérifiez également le statut HTTPS du second Virtual Host : ```blog.lx-y.ephec-ti.be```. 

![image](https://github.com/user-attachments/assets/ad8081db-f17a-43f4-92a6-7a64aa3a0762)

## 4.3.  Obtention manuelle d'un certificat pour le domaine

Si vous avez réalisé l'obtention d'un certificat wildcard, documentez la procédure et prouvez qu'elle fonctionne sur votre domaine (par ex. via des screenshots). 