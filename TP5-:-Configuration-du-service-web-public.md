### Mise en place de l'environnement de travail

Documentez ou mettez à jour votre documentation concernant votre infrastructure et votre environnement de travail : quels VPS sont utilisés pour quels services? 

Pour le service Web en particulier : quelle organisation utilisez-vous pour vos fichiers de config, sur Github et sur le VPS qui héberge le service Web? 
Organisation des fichiers :

### Sur le VPS :

* Chemin racine : /home/user/services/

* nginx/ : fichiers de configuration NGINX

* html/ : pages statiques et dynamiques (PHP)

* db/ : scripts SQL et fichiers .env pour MariaDB

### Sur GitHub :

Le dépôt contient :

* docker-compose.yml

* nginx.conf

* php/ (Dockerfile PHP)

* html/ (code source du site web)

* db/ (initialisation de la base de données)


# 1. Configuration de base d'un serveur web

Documentez la première version de votre configuration Web avec : 
 ### Premier site web : www.l1-4.ephec-ti.be

**Ce bloc permet d'accéder à une simple page HTML :**

* listen 80; : écoute sur le port HTTP

* server_name : le nom de domaine associé

```
events {
}
http {
	server {
	    listen          80;
	    server_name     www.l1-4.ephec-ti.be;
	    index           index.html;
	    root            /var/www/html/www/;
	}
} 
```


###  le Virtual Hosting
On peut héberger plusieurs sites sur la même machine grâce à la technique des virtual hosts :
Ici, on crée un second site qui répond au domaine blog.l1-4.ephec-ti.be avec son propre dossier.

```
server {
    listen 80;
    server_name blog.l1-4.ephec-ti.be;
    root /var/www/blog;
}

```

- la configuration des logs. 
```
log_format log_per_virtualhost '[$host] $remote_addr [$time_local] $status "$request" $body_bytes_sent';

access_log /dev/stdout log_per_virtualhost;

```

Cette configuration permet d’avoir des logs plus lisibles, ce qui est très pratique pour savoir quel site a été visité, par qui, à quel moment, et avec quel résultat : 

* log_format log_per_virtualhost : on définit ici un format de log personnalisé, qu’on appelle "log_per_virtualhost".

* [$host] : affichera le nom du site (www.l1-4.ephec-ti.be ou blog.l1-4.ephec-ti.be)

* $remote_addr : l’adresse IP du client

* $time_local : la date et l’heure de la requête

* $status : le code de réponse HTTP (comme 200, 404…)

* "$request" : la requête envoyée (GET, POST, etc.)

* $body_bytes_sent : le nombre d’octets envoyés au client

![image](https://github.com/user-attachments/assets/8aa81972-0ad6-48fe-98db-cfb7f518ce1a)



- Appliquez votre procédure de validation à votre configuration et prouvez, via quelques screenshots bien choisis et soigneusement expliqués, que chaque élément fonctionne comme attendu. 

# 2. Site web dynamique

- Documentez la mise en oeuvre de votre site web dynamique.  

## Structure de l'environnement

***
 * VPS utilisé : même VPS que le DNS 

 * Répertoire de travail : /home/user/services

 * Architecture :

        -nginx : serveur web statique et proxy FastCGI.

        - php : service PHP.

        - mariadb : base de données avec table products.

* DNS configuré pour :

        - www.l1-4.ephec-ti.be

        - blog.l1-4.ephec-ti.be (via CNAME)

## Contenu des services 

***
        - Site statique : page index.html indiquant le groupe

        - Page dynamique : products.php se connectant à MariaDB

## Configuration nginx
```
bindadmin@vps-75f0021f:/home/user/services/nginx$ cat nginx.conf 
events {}

http {
    log_format log_per_virtualhost '[$host] $remote_addr [$time_local] $status "$request" $body_bytes_sent';

    access_log /dev/stdout log_per_virtualhost;

    server {
        listen 80;
        server_name www.l1-4.ephec-ti.be;

        root /var/www/html/www;
        index index.php index.html;

        location / {
            try_files $uri $uri/ =404;
        }

        location ~* \.php$ {
            fastcgi_pass php:9000;
            include fastcgi_params;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        }
    }

    server {
        listen 80;
        server_name blog.l1-4.ephec-ti.be;

        root /var/www/html/blog;
        index index.html;

        location / {
            try_files $uri $uri/ =404;
        }
    }

   

}

```
* Le premier bloc server sert les fichiers PHP du site principal (www)

* Le deuxième bloc sert le blog statique via le virtual host blog.

* La directive fastcgi_pass permet à NGINX d’envoyer le code PHP au conteneur PHP-FPM

* Les logs personnalisés sont visibles avec docker logs nginx



- Rédigez une procédure de validation et les scenarii qu'elle comporte. 


* DNS : 

![image](https://github.com/user-attachments/assets/38a4a67c-1bbc-4a4e-9dda-9fb94c20e58d)

* La résolution DNS fonctionne : le domaine www.l1-4.ephec-ti.be est bien associé à une adresse IP du VPS

* Le serveur DNS répond correctement avec un enregistrement A.

* Aucune erreur détectée (NOERROR), ce qui confirme que la configuration DNS est opérationnelle.




*NGINX : 

![image](https://github.com/user-attachments/assets/f6828d40-5b37-4662-857c-f8847184176e)

*Virtual Host secondaire : 

![image](https://github.com/user-attachments/assets/14ab2ddc-4739-42f4-b1cd-193bb6ab7383)

les captures d’écran montrent que le site web s’affiche correctement. La page d’accueil affiche le titre "Bienvenue chez WoodyToys", ce qui confirme que :

* Le service NGINX est opérationnel.

* Le contenu HTML/PHP est bien servi.

* Le nom de domaine est correctement redirigé vers le bon conteneur via la configuration des virtual hosts.

*PHP : 

![image](https://github.com/user-attachments/assets/7d279953-a285-4c09-b4ac-125d560fe41b)

*Mariadb : 

![image](https://github.com/user-attachments/assets/27d381fe-38c8-4fc1-a341-a3fc65474f38)

**La validation croisée entre l’affichage navigateur et le contenu de la base de données prouve que :**

* La page PHP interagit correctement avec MariaDB.
* Les données sont dynamiques .
* La connexion entre PHP et MariaDB fonctionne via le réseau Docker interne.
* NGINX redirige correctement la requête vers PHP-FPM.


 

Le fichier docker-compose.yml définit les services suivants :

1. NGINX – Serveur web

* Fournit les fichiers statiques et reverse proxy pour les scripts PHP.

* Expose le port 80 pour rendre le site accessible depuis l’extérieur.

* Montre les fichiers du site via un volume Docker (./html/ → /var/www/html/).

* Utilise un fichier de configuration personnalisé : ./nginx.conf.

2. PHP – Interpréteur PHP (via PHP-FPM)

* Construit depuis un dossier local (build: php) contenant un Dockerfile.

* Interprète les fichiers .php situés dans ./html/.

* Reçoit les variables d’environnement via le fichier db.env (connexion à MariaDB).

3. MariaDB – Serveur de base de données

* Image officielle mariadb:11.1.

* Chargé automatiquement avec un script SQL d’initialisation via ./db/sql/.

* Utilise deux fichiers d’environnement :

* db/root.env : mot de passe root

* db.env : nom de base, utilisateur, mot de passe

* Contient la base de données woodytoys avec une table products.

4. DNS – Serveur DNS : 

* Fournit la résolution de noms via bind9.

* Ports 53 (TCP/UDP) exposés pour les requêtes DNS.

* Fichiers de zones stockés dans ./bind.


```
version: "3.8"

services:
  nginx:
    image: nginx:latest
    ports:
      - "80:80"
    volumes:
      - ./html/:/var/www/html/
      - ./nginx.conf:/etc/nginx/nginx.conf
    depends_on:
      - php

  mariadb:
    image: mariadb:11.1
    env_file:
      - db/root.env
      - db.env
    volumes:
      - ./db/sql/:/docker-entrypoint-initdb.d/

  php:
    build: php
    volumes:
      - ./html/:/var/www/html/
    env_file:
      - db.env

  dns:
    image: internetsystemsconsortium/bind9:9.18
    ports:
      - "53:53/udp"
      - "53:53/tcp"
    volumes:
      - ./bind:/etc/bind

```

La commande de lancement est :

```
docker compose up -d --build
```

* -d : démarre les conteneurs en mode détaché (en arrière-plan).

* --build : force la reconstruction du conteneur PHP à partir du Dockerfile.

*NGINX:
 
![image](https://github.com/user-attachments/assets/00adff85-fc05-4940-8e55-6ee7a2464c5b)

![image](https://github.com/user-attachments/assets/433e7ed1-a633-4797-a3c2-b810652940c8)


*PHP : 

![image](https://github.com/user-attachments/assets/72790e69-bf95-4d80-a1e9-c5c0928e0f80)

