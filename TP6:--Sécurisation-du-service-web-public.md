
2.1 Mise à jour du serveur
Afin de garantir que le serveur dispose des derniers correctifs de sécurité, nous effectuons une mise à jour complète avec la commande suivante :

sudo apt update && sudo apt upgrade -y

2.2 Désactivation des services inutiles

Il est important de limiter les services en cours d'exécution pour réduire la surface d'attaque.

Identification des services actifs
Pour afficher les services en cours d'exécution, on utilise la commande :

systemctl list-units --type=service --state=running

Désactivation des services inutiles : 

Si un service est jugé inutile, on peut l’arrêter avec la commande :

sudo systemctl stop <nom_du_service>

2.3 Vérification des ports ouverts

Seuls les ports strictement nécessaires doivent être ouverts. Nous pouvons lister les ports actuellement en écoute avec :


netstat -nltpu

Fermeture des ports inutiles

Si un port non essentiel est ouvert, on le bloque avec  firewalls :

sudo ufw deny <port>/tcp

(Remarque : Le port de Flask n'a pas besoin d'être ouvert dans notre cas.)

2.4 Installation et configuration des outils de protection

Pour renforcer la sécurité, nous utilisons :

firewalls : pour bloquer les connexions non autorisées.

Fail2Ban pour protéger contre les attaques par force brute.

Activation du pare-feu (UFW)

sudo ufw enable

Installation et activation de Fail2Ban

sudo apt install fail2ban -y
sudo systemctl enable fail2ban --now

Vérification du bon fonctionnement de Fail2Ban

sudo systemctl status fail2ban

Pour afficher les services protégés par Fail2Ban :

sudo fail2ban-client status

3. Sécurisation de Docker
3.1 Mise à jour de Docker
Il est crucial d'utiliser une version récente de Docker pour bénéficier des derniers correctifs de sécurité.

Vérification de la version installée

docker -v
Mise à jour de Docker si nécessaire

sudo apt install docker-ce docker-ce-cli containerd.io

3.2 Sécurisation des images Docker
Les images utilisées doivent être maintenues à jour et être vérifiées pour éviter d'utiliser des versions vulnérables.

Vérification des images disponibles sur le VPS

docker images

Vérification des ports exposés par les conteneurs

docker ps --format "table {{.ID}}\t{{.Image}}\t{{.Ports}}"


# 3. Sécurisation des données

## 3.1. Isolation de la base de données

- Documentez ici les modifications effectuées sur votre infrastructure pour isoler la base de données.  
- Etablissez une procédure de validation de l'isolation de la base de données.  

Nous allons créer deux réseaux Docker dans le fichier docker-compose.yml :

dmz_net → Contiendra Nginx

db_net → Contiendra PHP et la DB

Explication des modifications :
Réseau dmz_net : Ce réseau est dédié au service nginx et php, permettant une communication entre eux, mais isolant mariadb.

Réseau db_net : Ce réseau est dédié uniquement à mariadb et php, permettant à php d'accéder à la base de données tout en maintenant nginx isolé.

Réseau isolé : La séparation des réseaux dmz_net et db_net garantit que nginx n'a pas de communication directe avec mariadb, même si un pirate compromettait le serveur web.

procédure de test de connectivité :
la connectivité entre nginx et php (le ping réussit) :
commande : 
sudo docker exec -it nginx_nginx_1 ping nginx_php_1


la connectivité entre php et mariadb (le ping réussit) :
commande: 
sudo docker exec -it nginx_php_1 ping nginx_mariadb_1


la non-connectivité entre nginx et mariadb (le ping echoue) : 
commande: 

```
sudo docker exec -it nginx_nginx_1 ping nginx_mariadb_1

```

![Capture d'écran 2025-04-04 010816](https://github.com/user-attachments/assets/692d7e3a-67d8-4544-a9f9-288f4c0f96fa)


## 3.2. Configuration d'un utilisateur non privilégié

- Documentez les modifications effectuées
- Proposez une procédure de validation du fait que le serveur web ne peut pas effectuer d'opération dangereuse sur la DB. 


## 3.3.  Backup de la DB

- Documentez la procédure de backup de votre base de données. 
- Si vous avez réalisé le bonus proposé, documentez-le et prouvez son fonctionnement.    

## 3.4. Logs de la DB

- Documentez brièvement comment accéder aux logs de la DB. 

# 4. Sécurisation des communications avec HTTPS

## 4.1. HTTPS via un certificat auto-signé

### 4.1.1. Génération du certificat auto-signé avec OpenSSL

 - Montrez par un screenshot la mise en place de votre certificat auto-signé.  

{: .question }
>Que pense votre navigateur du certificat utilisé ?  Pourquoi ? Expliquez la problématique qui est ici mise en évidence.  

### 4.1.2. Configuration de Nginx en HTTPS pour le virtualhost ```www```

- Documentez la configuration en HTTPS de nginx.  Montrez via des screenshots bien choisi qu'elle est fonctionnelle.  


## 4.2. Obtention d'un certificat Let's Encrypt pour le site ```www```

Documentez et prouvez la mise en place du certificat let's Encrypt sur vos virtuals hosts.  

{: .question}
>1. Examinez les logs dans le fichier ```/var/log/letsencrypt/letsencrypt.log```
	- Trouvez les trois challenges ACME proposés par let's encrypt, et le token utilisé 
	- Trouvez la configuration nginx temporaire utilisée par certbot pour répondre au challenge
	- Quelle est l'URL où se trouve le token sur votre serveur nginx? 
	- Voyez-vous le certificat reçu? De combien de parties se compose-t-il? 
	- Où sont stockés les fichiers du certificat et de la clé privée générées par ```certbot```?
>2. Vérifiez votre configuration ```nginx```: qu'est ce qui a changé? 
>3. Vérifiez si votre site web possède à présent un certificat signé par Let's Encrypt et s'il est accepté par votre navigateur
>4. Examinez le certificat reçu avec l'outil OpenSSL, et identifiez les champs indiquant la signature du CA. 
>5. Vérifiez également le statut HTTPS du second Virtual Host : ```blog.lx-y.ephec-ti.be```.  Que se passe-t-il?  Comment pouvez-vous corriger ça ? 



## 4.3.  Obtention manuelle d'un certificat pour le domaine

Si vous avez réalisé l'obtention d'un certificat wildcard, documentez la procédure et prouvez qu'elle fonctionne sur votre domaine (par ex. via des screenshots). 