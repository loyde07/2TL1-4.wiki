### Mise en place de l'environnement de travail

Documentez ou mettez à jour votre documentation concernant votre infrastructure et votre environnement de travail : quels VPS sont utilisés pour quels services? 

Pour le service Web en particulier : quelle organisation utilisez-vous pour vos fichiers de config, sur Github et sur le VPS qui héberge le service Web? 

# 1. Configuration de base d'un serveur web

Documentez la première version de votre configuration Web avec : 
- la configuration de base pour le premier site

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


- le Virtual Hosting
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

Prouvez, via quelques screenshots bien choisis et soigneusement expliqués, le bon fonctionnement de chaque élément.   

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
- Rédigez une procédure de validation et les scenarii qu'elle comporte. 
* DNS : 
![image](https://github.com/user-attachments/assets/38a4a67c-1bbc-4a4e-9dda-9fb94c20e58d)

*NGINX : 
![image](https://github.com/user-attachments/assets/00adff85-fc05-4940-8e55-6ee7a2464c5b)

*PHP : 
![image](https://github.com/user-attachments/assets/72790e69-bf95-4d80-a1e9-c5c0928e0f80)

*Mariadb : 
![image](https://github.com/user-attachments/assets/27d381fe-38c8-4fc1-a341-a3fc65474f38)

*Virtual Host secondaire : 
![image](https://github.com/user-attachments/assets/433e7ed1-a633-4797-a3c2-b810652940c8)

- Documentez votre déploiement Docker Compose, et vérifiez, via la même procédure de validation que plus haut, que tout fonctionne de la même manière qu'à l'étape précédente.  

Afin de simplifier la gestion et le démarrage de l'infrastructure web dynamique, nous avons utilisé Docker Compose. Celui-ci permet de lancer en un seul fichier :

- un serveur NGINX .

- un service PHP capable d’exécuter du code PHP,

- un serveur MariaDB hébergeant la base de données du catalogue WoodyToys.

- Docker-compose.yml : 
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


