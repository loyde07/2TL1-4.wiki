# TP10 : High Scalability on Woodytoys

# 1. Micro-services

## Expliquez comment vous avez divisé votre infrastructure en différents micro-services, en illustrant par un schéma.  

Par rapport au TP précèdent, le service API à été divisé, chacun disposant d'une fonction propre. On arrive alors avec 3 api distinctes `Product`, `Misc` et `Order` passant ainsi à une structure typique de micro-service

## - Qu'avez-vous dû adapter dans vos containers pour implémenter ces changements ?

1. Créer la structure
Pour chaque micro-service, on à copier le dossier API et les renommer par leur services spécialisé. 

API |

    |---> api_misc

    |---> api_product

    |---> api_order

2. Adaptation du `build_push.sh`

On a du remplacer woodi_api par les trois nouvelles images des trois nouveau sous services de api donc on a ajouter et push les nouvelles images sur le docker hub.

```bash
#!/bin/bash

# avec le "set -e" , je suis assuré que rien ne sera pushé si un seul build ne c'est pas bien passé

set -e

default_version="22"
version=${1:-"$default_version"}

# Build et tag des images
docker build -t mumu17/woody_api_misc:"$version" api_misc
docker tag mumu17/woody_api_misc:"$version" mumu17/woody_api_misc:latest

docker build -t mumu17/woody_api_orders:"$version" api_orders
docker tag mumu17/woody_api_orders:"$version" mumu17/woody_api_orders:latest

docker build -t mumu17/woody_api_products:"$version" api_products
docker tag mumu17/woody_api_products:"$version" mumu17/woody_api_products:latest

# Push des images
docker push mumu17/woody_api_products:"$version"
docker push mumu17/woody_api_products:latest

docker push mumu17/woody_api_orders:"$version"
docker push mumu17/woody_api_orders:latest

docker push mumu17/woody_api_misc:"$version"
docker push mumu17/woody_api_misc:latest

```

3. Docker-compose.yml

On a du adapter le fichier docker-compose.yml comme en séparant le service API en trois distinct:

```yml
  api_misc:
    image: mumu17/woody_api_misc
    restart: always
    networks:
      woody_net:
        aliases:
          - api_misc
    deploy:
      replicas: 2

  api_orders:
    image: mumu17/woody_api_orders
    restart: always
    networks:
      woody_net:
        aliases:
          - api_orders
    deploy:
      replicas: 2

  api_products:
    image: mumu17/woody_api_products
    restart: always
    networks:
      woody_net:
        aliases:
          - api_products
    deploy:
      replicas: 2

```

## - Qu'avez-vous changé dans votre configuration nginx? 

```.conf
limit_req_zone $binary_remote_addr zone=gateway:1m rate=5r/s;

server {
  listen 8080;

  location /api/misc {
    limit_req zone=gateway;
    limit_req_status 429;
    proxy_pass http://api_misc:5000/;
  }
  location /api/orders {
    limit_req zone=gateway;
    limit_req_status 429;
    proxy_pass http://api_orders:5000/;
  }
  location /api/products {
    limit_req zone=gateway;
    limit_req_status 429;
    proxy_pass http://api_products:5000/;
  }
  location /api/ {
    limit_req zone=gateway;
    limit_req_status 429;
    proxy_pass http://api_misc:5000/;
  }

  location / {
    proxy_pass http://front:80;
    limit_rate 300k;
  }
}
```

Avec l'instruction `location`, on va rediriger vers les services backed pour chaque services.
Pour chacune des routes, on la redirige vers son conteneur sur le port 5000 exposé dans `main.py` (de chaque API spécialisé)

On limite également les requêtes et sur le service à 5/s (par ip) Pour éviter qu'on appuie comme un débile sur les boutons pouvant amener à des bugs  

Il ya également redirection de toutes les routes commençant par /api qui seraient non référencer à se rediriger vers `misc` comme par défaut. 


# 2. Communication Asynchrone

Expliquez comment vous avez mis en place votre messagerie RabbitMQ.  Qui émets les messages?  Que contiennent-ils? Qui les reçoit?  Documentez votre configuration RabbitMQ et indiquez ce que vous avez du changer au niveau du code ou de la configuration des éléments pré-existants de votre infrastructure. 

**Explication :** 

Dans notre projet, nous n'avons pas utilisé RabbitMQ comme système de messagerie, mais nous avons mis en place une solution similaire en utilisant Redis. Redis permet en effet d'établir une communication asynchrone entre microservices grâce à son mécanisme Pub/Sub (publication/souscription). 

Pour mieux comprendre, concrètement, dans notre cas, le service api_order joue le rôle d'émetteur : lorsqu'une commande est créée, il envoie un message (au format JSON) via un canal Redis.

**Création des commandes :**
![Capture d'écran 2025-05-30 124933](https://github.com/user-attachments/assets/fc2e927d-b7d8-4b5a-b4f8-c677eec1f0ad)

**Envoie de la commande dans le canal Redis "order":** 
![Capture d'écran 2025-05-30 124957](https://github.com/user-attachments/assets/af83f8d5-b6f4-475b-8063-edf6ff7455bd)

De son côté, le service api_products agit comme récepteur donc celui qui écoute et réagit au message. Donc le api_products reçoit le message, décode le format json et traite la commande 

![Capture d'écran 2025-05-30 124752](https://github.com/user-attachments/assets/e0fcfbf3-576d-451d-9ae0-bca6f85fc8d8)

On a également rajouté Redis dans le fichier "docker-compose.yml" : 
![Capture d'écran 2025-05-30 110359](https://github.com/user-attachments/assets/3c054c9c-2473-4c7a-987a-5a20d9a1318d)

# 3. API Gateway
On a protégé l'APi contre l'utilisation abusive en mettant en place une limitation du nombre de requêtes. On a crée la zone **api_limit** pour autoriser 1 requête par seconde **rate=1r/s** par addresse IP : 

![image](https://github.com/user-attachments/assets/e44efebc-a2c6-4621-92d9-b85ea17c5579)

Ensuire ,On a appliqué cette règles aux routes /api/ dans les virtuals hosts (www et blog).Cela permet de limiter les appels excessifs provenant d'une m^me machine et de renvoyer une erreur **429** ( Too Many Requests) si la limite est dépassée:

![image](https://github.com/user-attachments/assets/daff1693-e0ac-49cd-8621-660fd28080a5)

on a effectué un test pour vérifié que la limitaion de requêtes est bien active sur les routes /api/ de www.l1-4.ephec-ti.be.On a utilisé ```for i in {1..20}; do curl -o /dev/null -s -w "%{http_code}\n" https://www.l1-4.ephec-ti.be/api/products; done``` afin d'envoyer 20 requêtes rapidement depuis une seule machine :

![image](https://github.com/user-attachments/assets/3eb3b4c9-7cf3-40c5-9120-7860a01440a0)

 
 