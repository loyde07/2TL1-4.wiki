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
- Appliquez votre procédure de validation à votre configuration et prouvez, via quelques screenshots bien choisis et soigneusement expliqués, que chaque élément fonctionne comme attendu. 
- Documentez votre déploiement Docker Compose, et vérifiez, via la même procédure de validation que plus haut, que tout fonctionne de la même manière qu'à l'étape précédente.  
