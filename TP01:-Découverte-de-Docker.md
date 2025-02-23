#### Noms des auteurs : 
- Diallo Alhssanesanée
- Bouziani Rajae
- Mayala-Luneko Loyde

#### Date de réalisation : 
- 16/02/2025


## 1. Premier container

### 1.1. Hello World 

En exécutant la commande "docker run hello-world", on a comme retour :
![Capture d'écran 2025-02-08 202224](https://github.com/user-attachments/assets/abf199e9-2df5-492d-b2ae-ca6eb1495671)

Cette commande nous permet de voir si Docker est bien fonctionnel. 
En effet, Docker recherche l'image "hello-world" en local et, si elle est absente,  il la télécharge depuis Docker Hub. Il crée ensuite un conteneur, exécute son contenu et affiche un message confirmant son bon fonctionnement `Hello from Docker !`

### 1.2.  Observer un container

Grace à la commande `docker container ls -a` on peut retrouver les informations sur le container créer au point précedent (pour répondre aux questions, ici on prendra en compte que el premier containers ayant été crée). :

![Capture d'écran 2025-02-08 205115](https://github.com/user-attachments/assets/fc7a2e24-56b1-40a4-a05c-9d32c0414ef0)
 
1. Quel est son identifiant ? 
- Le conteneur a pour identifiant "e66372396aa6".
2. Quel est son nom ? 
- Son nom est upbeat_elbakyan. 
3. Quel est son état ? 
- Son état actuel est "Exited (0) 5 minutes ago" ce qui veut dire qu'il s'est arrêté avec succès il y a cinq minutes.
4. Quel est le nom de son image?  Avez-vous vu au point 1.1. d''où cette image provenait?  
- Le nom de son image est "hello-world" qui provient de Docker Hub.
5. Quelle commande le container a-t-il exécuté? 
- La commande exécutée par le conteneur est "/hello". 
6. Si vous avez installer Docker Desktop, pouvez-vous retrouver ces mêmes informations dans l'interface graphique? 
- Toutes ces informations peuvent également se retrouver dans l'application Docker Desktop dans l'onglet "Containers" 

![Capture d'écran 2025-02-08 210456](https://github.com/user-attachments/assets/e54d1f76-e031-4e9f-84a3-6d5a2b06d279)


### 1.3. Les images 

1. Quelles informations voyez-vous?  Quel est le lien avec ce que vous avez observé auparavant? 

Lors de l'exécution de la commande "docker image ls", on a ceci comme retour : 
![Capture d'écran 2025-02-08 210944](https://github.com/user-attachments/assets/a8641969-62ad-43e8-a883-152216e9a4e5)

Suite a cette commande on voit comme information : 

- Le nom du dépôt de l'image : hello-world
- Son Tag : latest (donc la version la plus récente de cette image sur Docker Hub)
- ID de l’image : d715f14f9eca
- Sa date de création : il y a 2 semaines
- Sa taille : 20.4 kB

Lors de l'exécution de la commande "docker run hello-world", Docker a procédé à un téléchargement de l'image depuis Docker Hub si celle-ci était absente localement. Ensuite, un conteneur a été créé et lancé. 
Lorsque l'on exécute la commande "docker image ls", la présence de l'image "hello-world" dans la liste indique que celle-ci est désormais stockée localement sur le système. 

2. Comparez l'output de cette commande avec la vue correspondante de l'interface graphique.  

L’interface graphique de Docker Desktop, sous l'onglet "Images", contient également les même informations où l'on retrouve le nom, le tag, l’ID, la taille et la date de création de l'image.
![Capture d'écran 2025-02-08 211803](https://github.com/user-attachments/assets/df523ac0-994d-41ec-bbde-4a39dd2bba61)

3. Essayez de trouver la commande qui vous permettra de supprimer cette image.  C'est une bonne idée de ne pas conserver les images non utilisées sur votre système de fichiers : même avec la mutualisation de couches, elles prennent de l'espace sur le disque! 

La commande utilisé pour supprimer l'image est : "docker rmi id_de_l'image", en occurrence, dans notre cas : " docker rmi d715f14f9eca"
Les images ne peuvent pas être supprimées directement si elles sont utilisées par un ou plusieurs conteneurs
(peu importe qu'ils soient en exécution ou en arrêt).  
On doit d'abord supprimer le ou les conteneur(s) avant de pouvoir supprimer l'image. 
La commande pour supprimer le ou les conteneur(s) : "docker rm id_du_conteneur"

![Capture d'écran 2025-02-08 215312](https://github.com/user-attachments/assets/d4fc7a59-3c3c-4b96-a192-61bf0992b236)


## 2. Utiliser un container

### 2.1. Interagir avec un container

Tout d'abord, il nous faut lancé la commande : `docker run -it ubuntu bash`, nous permetant d'intéragir avec un container et cela aura pour effet de changer le prompt du terminal que voici :

![image](https://github.com/user-attachments/assets/f8b77ad5-0cda-44d1-8839-127de5cf2b58)


1. A quoi servent les options ```i``` et ```t```dans la commande ci-dessus? 
  - i (interactive) : Garde le conteneur attaché au terminal pour permettre l’interaction. 
  - t (pseudo-TTY) : Alloue un terminal virtuel pour une meilleure expérience en ligne de commande.

2. Chaque container Docker est destiné à exécuter une commande unique.  Quelle est-elle dans ce cas-ci?
 
  - Un conteneur Docker fonctionne comme un processus isolé sur une machine. Il démarre en exécutant une seule commande principale , ici **bash**, et le conteneur reste actif tant que cette commande est en cours d’exécution. Si cette commande se termine, le conteneur s'arrête immédiatement.

3. Dans le container, quels sont les processus présents?  Et leurs PIDs? 

En exécutant la commande `ps -A`, on peut alors lister les processus en cours d'exécution dans le programme.
 
  - ![image](https://github.com/user-attachments/assets/ff607f2a-df90-4937-84f7-fae2acb46453)
  - PID 1 : C’est le processus principal du conteneur (lancé par docker run -it ubuntu bash).
  - PID 9 :  C'est le PID de la commande lancé pour lister les processus.

4. Avec quel utilisateur êtes-vous loggé? 
   - root, Par défaut, Docker exécute les conteneurs avec l’utilisateur root. Cela signifie que vous avez tous les droits à l’intérieur du conteneur.

5. Votre container a-t-il accès à Internet?  Qui est son résolveur? 

  - Pour ce faire, nous avons du réinstaller la commande ping qui, par défaut, n'était pas installé dans cette version minimaliste de bash à l'aide de la commande `apt update && apt install -y iputils-ping`. Ensuite en lançant la commande `ping google.com` on obtient naturellement :

![image](https://github.com/user-attachments/assets/7fceebe0-96d0-43ec-921c-1cbe7f4a2244)

Ce qui prouve qu'il y a une connexion et que le système parvient à résoudre les noms de domaine en adresse IP.

  - On peut également voir l'adresse IP du résolveur en affichant le fichier de configuration de celui ci, à l'aide de la commande `cat /etc/resolv.conf` qui permet de voire l'adresse ip du resolver `nameserver 192.168.65.7`:

![image](https://github.com/user-attachments/assets/08ef860e-7af8-43e5-8a2e-7bad3fc170b4)


### 2.2. Inspecter un container

1. Chaque container dispose d'une interface réseau.  Quelle est l'adresse **IP** de l'interface de votre container? 

- Pendant que le container de l'image Ubuntu est en cours d'éxécution, on peut inspecter ses élément pour en voir les détails grace à la commande 
`docker inspect <ID>` avec comme ID celui du container d'ubuntu et on peut trouver l'adresse IP de l'interface dans la section Network :
 
![image](https://github.com/user-attachments/assets/98883ca4-4c2f-4b99-afc1-8bc181d3284d)

- On peut également utiliser l'option --format comme ceci `docker inspect --format='{{.NetworkSettings.IPAddress}}' 8b46cc787bbc
` ceci nous donne le même résultat.

- On peut également voire l'information dans l'application :
![image](https://github.com/user-attachments/assets/4e45a3f2-066b-4988-85ff-31cd8f694048)

2. Votre container a-t'il des **ports** ouverts?  
On peut lancer la commande `docker inspect --format='{{.NetworkSettings.Ports}}' 8b46cc787bbc` qui nous le résultat suivant:

![image](https://github.com/user-attachments/assets/a3131a78-f8e6-41d0-9699-958176ae858f)

### 2.3. Faire tourner un service dans un container
1. Qu'avez-vous observé au niveau des "ports" ? Expliquez et illustrez votre réponse. 
- Comme observé au point précèdent, on peut voire l'absence de ports actif sur l'interface. Etant donné que le containeur à été lancé sans l'option -p, aucun port n'est rendu accessible depuis l'extérieur.

- avec `docker run --name=mon-serveur-web nginx`, le conteneur est lancé avec l’image nginx, et le serveur web tourne bien à l’intérieur du conteneur.
Nginx écoute sur le port 80 interne du conteneur. Mais aucun port n’est exposé sur l’hôte, donc il n’est pas accessible de l’extérieur.

![image](https://github.com/user-attachments/assets/275e0464-0f38-4c14-85f8-d0c5be623af9)
ici, on peut voir que les ports sont vides

- avec `docker run -p 80:80 --name mon-serveur-web nginx`, en exécutant le container sur l'image de nginx, cette fois, Docker mappe le port 80 du conteneur vers le port 80 de l’hôte. Nginx est maintenant accessible via `http://localhost` ou l’IP de votre machine.

![image](https://github.com/user-attachments/assets/456fa22a-993a-435b-bb51-e19b69ebc3cc)
- Le port 80 du conteneur est maintenant accessible sur le port 80 de l’hôte. On peut maintenant accéder au serveur Nginx depuis un navigateur.

![image](https://github.com/user-attachments/assets/0c22aab0-2f79-4bfb-9d51-f5a08908a61b)
- via `http://localhost`

## 3. Construire des images

### 3.1. Figer un container 

Avant de changer le contenu de la page d'accueil du serveur, nous nous sommes assurer de son bon fonctionnement via la commande `docker ps`. Ce qui nous a permis de voir les conteneurs en cours d’exécution. 

![Capture d'écran 2025-02-09 143411](https://github.com/user-attachments/assets/ef9953b4-110c-451a-8c3c-e164d776ba91)

Une fois dans le conteneur, nous avons personnalisé l'environnement en installant des outils supplémentaires (via les commandes `apt update` puis `apt install nom_de_l'outil_à_installer`), comme "nano" pour l'édition de texte ou encore "netstat" pour observer les connexions réseaux afin de s'assurer que le serveur écoute bien sur le bon port. 

Pour finaliser la personnalisation du containeur, nous avons modifié la page d’accueil en éditant le fichier situé dans le répertoire "/usr/share/nginx/html", plus précisément le fichier index.html, où nous avons inscrit le contenu de notre nouvelle page d’accueil.

![image](https://github.com/user-attachments/assets/4d714ebd-8277-4de5-a9a8-11cdfb012cb6)

Afin de rendre les modifications permanentes, nous avons créer un snapshot du conteneur, et à partir de ce snapshot, créer une image Docker qui intègre toutes vos modifications
Pour créer l’image à partir du conteneur, on va utiliser la commande  `docker container commit mon-serveur-web nginx`

![Capture d'écran 2025-02-09 163916](https://github.com/user-attachments/assets/93dd7eaf-5aeb-49d3-bc52-035efba13f08)

Pour vérifier que l’image a bien été créée, on va utiliser la commande `docker images`. Cette commande affiche la liste des images Docker disponibles.
![Capture d'écran 2025-02-09 163958](https://github.com/user-attachments/assets/a3655abd-70ec-4ed5-b86c-757bdad9887a)

Une fois l’image créée, on arrête le conteneur pour libérer le port 80 : 
![Capture d'écran 2025-02-09 164053](https://github.com/user-attachments/assets/bdcf0aec-6971-40da-95dc-45449295b4ee)

On va ensuite créer et démarrer un nouveau conteneur à partir de cette image pour tester que l'image fonctionne via la commande `docker run -d -p 80:80 --name new-serveur nginx`:
 
![Capture d'écran 2025-02-09 165149](https://github.com/user-attachments/assets/83983121-8301-4628-b868-d7a2b780b7d7)
Le nouveau conteneur créé : 
![Capture d'écran 2025-02-09 173434](https://github.com/user-attachments/assets/d71d853a-0921-4af4-ad8d-a115f4f9bd59)
Ainsi, les modifications ci-dessus faites sur la page d'accueil restent permanentes. 

### 3.2. Créer une image sur base d'un Dockerfile

On crée donc un Dockerfile dans lequel se trouve une série d'instruction pour construire une image Docker. 
On part donc d'une image nginx, on installe des outils utiles (tels que nano, ou net-tools) et on copie un fichier index.html personnalisé pour modifier la page d’accueil. 
Une fois le Dockerfile et index.html placés dans un même répertoire, nous avons exécuté la commande `docker build -t mon-nginx-docker` pour générer la nouvelle image. 

![image](https://github.com/user-attachments/assets/f0275b34-eca4-4ae0-9b2a-9b5227d2115c)

On peut également le voir dans l'application Docker Destop qu'il y a une nouvelle image générée

![image](https://github.com/user-attachments/assets/e6d6ccc2-0258-4021-b8d3-b7736693b09e)

On l'affiche dans le navigateur et on voit que la page  d'accueil a bien été crée selon notre personnalisation 

![image](https://github.com/user-attachments/assets/41e3072f-359a-4282-8d99-6a743d3703a5)

![image](https://github.com/user-attachments/assets/0d89027d-3d3e-4fba-b7fb-55dc23b87284)


## Exercices récapitulatifs

Documentez ici la réalisation des exercices, via des explications et des snapshots. 
### 4.1. Démarrer un serveur Web Apache
1. Trouvez une image Apache sur le Docker Hub

Pour ce faire on peut soit utiliser la commande docker search ou alors aller sur el site officiel docker et trouver une image correspondante pour apache. Nottament on a utiliser `apache2` au cour du premier quadrimestre et on tombe sur l'image `ubuntu/apache2`

- ![image](https://github.com/user-attachments/assets/91ebb7ab-26db-4730-9220-c4767baf5846)

- ![image](https://github.com/user-attachments/assets/0ce1ea08-2fee-41af-911a-02d0e59f9730)

2. Démarrez un container sur base de cette image et vérifiez qu’il fonctionne sur localhost via votre navigateur.

Nous avons vu aux points précédent comment lancer un container sur base d'une image, principe est le même alors on va exécuter la commande `docker run -d -p 80:80 -p 8080:8080 --name mon-apache-server ubuntu/apache2` (On ajoute l'option `-p 8080:8080` car effectivement on en aura besoin pour la suite)

- ![image](https://github.com/user-attachments/assets/5d6b7d57-50e8-487c-90f1-f13b91186221)

Ce qui nous donne accès à la page suivante :
- ![image](https://github.com/user-attachments/assets/17d9d228-1b49-422f-8920-e121f6395ef0)

3. Créez un second virtualhost sur le port 8080.
- La première étape consiste à accéder au container via bash en utilisant la commande `docker exec -it mon-apache-server bash`.
- Afin de me faciliter la tache je vais installer les outils diagnostique tel que `ping`, `netstat` et `nano`. 
- Permettre que le serveur soit en écoute sur le port 8080 dans le fichier `/etc/apache2/ports.conf` en lui ajoutant la ligne `Listen 8080`

![image](https://github.com/user-attachments/assets/63fdb52c-ec90-49d8-aadb-f146dcccff1e)

- Créer les répertoire avec `mkdir -p /var/www/site8080` et `mkdir -p /var/www/site80`, leurs pages pour les site à la même adresse dans un fichier `index.html` 

![image](https://github.com/user-attachments/assets/a4fdd00c-128c-4d60-88af-7de984949676)


![image](https://github.com/user-attachments/assets/08851731-3e72-4576-a157-c4a37da513bf)

- Créer les fichier de configuration des Virtual Host qui seront contenu dans `etc/apache2/sites-available/` que l'on va nommer respectivement `site8080.conf` et `site80.conf`.
- Activer les modules pour le virtual host du site créer `a2ensite site8080` et `a2ensite80` et relancer le service apache `service apache2 reload`
- On peut également vérifier que les sites sont bien sur ecoute en tcp sur les ports correspondants avec `netstat -nltpu`.

![image](https://github.com/user-attachments/assets/11162496-8f78-413a-afb0-85db39987867)

- Enfin on peut tester si cela à fonctionner et accéder au site via [localhost:8080] et [localhost:80] pour tomber sur les pages qu'on à créer

![image](https://github.com/user-attachments/assets/1c743a18-2e5b-4421-9e5e-d43d4e47d362)

![image](https://github.com/user-attachments/assets/027e899a-494f-49cc-8827-0c1f92aa171e)

5. Créez un Dockerfile permettant d’obtenir une image avec votre configuration Apache personnalisée.

- premièrement on va créer le repertoire qu'on va appeller "mon-apache-docker" Le dossier va contenir le dockerfile, et les fichier de config nécessaire à la création de l'environnement.

- On sait qu'on aura besoin des repertoires qui contiennent la page index.html pour chaque site respectif et des fichiers de configuration des vhost. On va aussi devoir installer les outils diagnostiques. Activer les modules et les sites pour les vhost. définir les ports sur lequel seront ouvert les vhosts.

- Ce qui nous amène à avoir ce répertoire et ce Docker file : 

![image](https://github.com/user-attachments/assets/895a66f8-6df7-4ce6-a8a3-8209810b334c)
le contenu des fichiers sont identiques à ceux du point précédent

- Pour l'activer il suffit de construire son container depuis le répertoire du dockerfile `docker build -t mon-apache-image .` et ensuite de le lancer avec la commande `docker run -d -p 80:80 -p 8080:8080 --name mon-apache-personnalise mon-apache-image`

![image](https://github.com/user-attachments/assets/46f365aa-2469-4faf-a5d2-db30318f7a74)

![image](https://github.com/user-attachments/assets/6596a986-d708-4c7e-9c24-96c2024b9213)
 

### 4.2. Lancer un résolveur Bind dans un container Docker

- Sur les suggestion de chat gpt, on utilise ici l'image `ubuntu/bind9`

![image](https://github.com/user-attachments/assets/301336bd-1adf-4469-bc25-bcd71dc9434d)

- Pour créer et lancer le container sur base de cette image, on rappel que dns utilise le protocole transport d'udp par défaut et que son port à lui est le 53 c'est pourquoi on exécute la commande de la façon suivante:

`docker run -d --name mon-dns-server -p 53:53/udp ubuntu/bind9`

![image](https://github.com/user-attachments/assets/498d07f6-c9ef-43fa-8cd6-768b691e619e)

- A présent on peut tester l'outils résolveur avec la commande nslookup qui permet de donner le serveur qui sera responsable de la résolution de nom à savoir notre machine local en tapant dans le terminal `nslookup google.com localhost` et on bel et bien en repose l'adresse IP du domaine google.com .

![image](https://github.com/user-attachments/assets/92baa3fb-b514-42f8-951b-b5942a4c7c27)

1. Quelle configuration avez-vous effectuée au niveau des ports ? 
2. Qu'avez-vous observé dans la trace Wireshark qui prouve que la configuration est correcte?  Illustrez avec un screenshot de la capture. 


### 4.3. Container avec script Python
