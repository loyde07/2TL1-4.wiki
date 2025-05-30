# TP9 :  High Throughput on Woodytoys

# 1. Un nouveau service Web pour WoodyToys avec Docker Stack

## Découverte du service Web 

- Expliquez sur votre Wiki pourquoi l'utilisation de la directive `build`ne convient pas dans le contexte Docker Swarm. 

La directive `build` sert à quoi ? Elle sert à construire une image Docker en local à partir de Dockerfile. Sauf que, docker swarm fonctionne différemment vus qu'il s'agit d'un système de déploiement réparti sur plusieurs machines et donc lors du déploiement les hôtes du Swarm(on appelle aussi  nœuds) n'ont pas accès au code local ni au Dockerfile de chaque machine. Du coup, les images docker doivent être construite et accessible sur un registre (comme Docker Hub), ce qui permettra à chaque nœuds de télécharger directement l'image. 
Pour ce fait, l'image doit être construite puis, comme dit précédemment, elle doit être publiée dans un registre et donc dans le ficher docker-compose.yml êtree remplacer par "image:" dans la section "build:" 

- Documentez sur votre Wiki les flux de données présents, en vous basant sur un schéma commenté.  

<img src="../img/woody_base.png" width="700" />
<figcaption><small>Stack Woodytoys</small></figcaption>

![Capture d'écran 2025-05-29 122550](https://github.com/user-attachments/assets/cd0455b0-614f-4cfd-bbbc-4a863814841f)


On a 5 élément importants: 

* l'utilisateur (donc le client web),
* Le reverse Proxy (nginx),
* le front (html/css/js),
* l'API (flask) et, 
* la DB (mySql)

**Explication du schéma :**

* **Utilisateur (client web) → Reverse Proxy :** Le client web va envoyer des requêtes http via son navigateur vers le reverse proxy (qui est donc l'intermédiaire entre le client et les services internes) 
* **Reverse Proxy -> Front ou API (selon le ce qui est demandé) :**
*  ==> **Reverse Proxy -> Front :** Le reverse Proxy redirige les requêtes du client destiné au front vers le front qui lui va lui servir le html/css et js de l'interface de l'utilisateur. 
*  ==>  **Reverse Proxy -> API :** Le reverse Proxy redirige les requêtes du client destiné à l'API vers l'API qui lui traite la demande. 
* **API -> DB :** L'API interroge la base de donnée afin de prendre, récupérer les données que celui-ci lui renvoie. 
 
Et donc le chemin inverse se fait : **la DB** lui donc renvoie les données à **l'API** que lui va récupérer et transmettre au **Reverse Proxy** et le Reverse Proxy le renvoie **au client web**, que par la suite du coup le navigateur **(via le front)** va afficher ces données à l'utilisateur dans son interface. 


## Déploiement sur Swarm

- Documentez l'adaptation du service afin de le faire tourner sur Swarm. 

Les images Docker ont été construite et ensuite mise sur Docker hub via un dossier script `build_push.sh`. 
Le script : 

![Capture d'écran 2025-05-18 212107](https://github.com/user-attachments/assets/e1d826c3-9ae1-4c5a-92e2-7e7767e636e8)

Ensuite, le fichier `docker-compose.yml` a été modifié, vus que Docker Swarm ne gère pas la directive build on a remplacer celui-ci par l'image qui ajoutée sera sur Docker Hub

![Capture d'écran 2025-05-18 213606](https://github.com/user-attachments/assets/5b3c3f71-c129-4e5b-a7e3-7ba3bfeed7f0)

Ensuite, on déploie swarm via la commande : 

```
docker stack deploy -c docker-compose.yml woodytoys
```
![Capture d'écran 2025-05-18 213550](https://github.com/user-attachments/assets/7fca2f17-8799-44b7-b326-ffb95eddb987)

Et on vérifie les services qui tournent via la commande: 

```
docker stack services woodytoys
```
![Capture d'écran 2025-05-30 101223](https://github.com/user-attachments/assets/80bc3484-32eb-47c5-abf0-25b042a2a56e)

- Documentez vos observation et analyses des limitations, en détaillant les performances chiffrées observées. 

On vérifie les limitations via à la commande : 
```
time wget -r <URL>
```
Donc la commande permet de voir le temps que mon serveur répond à une téléchargement le contenu de mon site. 

![image](https://github.com/user-attachments/assets/ad2569df-244e-422e-b5af-d03df0dae182)

* real : correspond au temp total 
* user: utilisateur CPU 
* sys : CPU système


### **- Documentez votre campagne de mesure**

Pour évaluer les perfromances on utliser donc la commande : 
```
time wget -r <url>
```
Et en utilisant la commande, afin d'obtenir à des résultats plus concrets, on a modifier le nombre de réplicas dans le fichier `docker-compose.yml`  en ajoutant à chaque fois un réplicas en plus pour les services api, db; front et reverse-proxy. 

L'objectif est de voir si cette augmentation améliore les performances (ex: temps de réponse plus rapide) 
(voir la réponse à la question ci-dessous) 

### **Questions**: 

==> 1. Est-ce que l'augmentation du nombre de réplicas résout les problèmes ? Répondez en comparant les premiers chiffres de performance observés avec des mesures effectuées après la modification.  Pour chacune des trois limitations, commentez les éventuelles améliorations en étant critiques (les limitations artificielles ne sont peut-être pas représentatives de la réalité). 

Performances avant changement de nombre de réplicas :  

![image](https://github.com/user-attachments/assets/8c7b7e5d-21c4-499e-92d4-499774fa6b93)

 => On constate que la page s’est bien chargée, mais avec un temps de réponse modéré

Performances après changement de nombre de réplicas : 

![image (1)](https://github.com/user-attachments/assets/cba5f41a-89fe-44e1-bd68-89e4ddfd39ad)

=> Dans notre cas, on observe une toute petite augmentation du temps d'exécution. Théoriquement, l’augmentation du nombre de réplicas devrait améliorer les performances, car cela permet de répartir les requêtes entre plusieurs VPS, réduisant ainsi la charge sur chaque serveur. Cependant, dans notre cas, cette amélioration reste peu significative : la différence de performance n’est pas réellement perceptible.

>2. Est-ce qu'il y des choses que vous pouvez mettre en place au niveau de Docker Swarm (outre les réplicas) pour améliorer les performances ? (Hints: `healthchecks`(pour l'api) et `placement constraint` (pour la database)

Oui, par exemple le healthcheck et le placement constraint que l'on peut ajouter dans le docker-compose.yml.

* Le healthcheck (pour API) : permet de vérifier souvent si le service est fonctionnel parce que par exemple, elle permet de voir si l'API répond bien aux requêtes et donc ca permet de voir rapidement si ile service est lent ou bien en panne 
* Le placement constraints (pour la DB): on le met pour s’assurer que la base de données ne tourne que sur le nœud manager du cluster Swarm. Car comme le nœud manager et le plus stable et sécurisée si il y  a de nouveau un déploiement cela permettra que la base de donnée soit déplacer ce qui permet de protéger les données.

# 2. Mise en place d'une cache
L’ajout de Redis à notre stack se fait en configurant un service spécifique dans docker-compose.yaml :

![image](https://github.com/user-attachments/assets/63f44c1f-2049-4096-80b5-c18552cae034)

Cela permet d’initialiser un cache Redis partagé entre les trois VPS , afin d’optimiser l’accès aux données les requêtes fréquentes.On  commencé par créer le dossier flask-app à l’intérieur du répertoire /home/user/services/nginx/. Ce dossier contient les fichiers principaux de notre application Flask.
* main.py : le fichier principal contenant notre logique Flask, incluant la connexion à Redis.
* requirements.txt : liste des dépendances Python nécessaires(flask ,redis), une connexion est initialisée dans le fichier main.py avec : 
```
cache = redis.Redis(host='redis', port=6379, db=0)

```
* Dockerfile.

lors d'une requête , on commencera dd'abord par vérifier si "products" se trouve en cache, flask renvoie cette valeur immédiatement ce qui permet une réponse rapide sans interroger la base de données  : 
```
    cached_data = cache.get("products")

```
Sinon ,une requête plus lourde est effectuée en interrogeant directement la base de données.
```
if cached_data:
        print("Données servies depuis Redis")
        return jsonify(json.loads(cached_data))
```

une fois les données récupéreés, elles sont stockées dans le cache sous la clé "products" pour durée de 60 secondes afin d'optimiser les requêtes suivantes.
```
    cache.setex("products", 60, json.dumps(result))

```
Nous avons utilisé la commande ```time wget https://www.l1-4.ephec-ti.be/api/products``` pour mesurer le temps de réponsse de l’API. Les deux exécutions successives ont affiché un temps similaire, d’environ 0.128 secondes, que ce soit avant ou après la mise en cache via Redis.

Cette absence de différence notable peut être expliquer par le fait que l’endpoint /api/products retourne l'intégralité de la table, sans tri ni filtrage spécifique. Dans ce cas, même sans cache, la requête SQL est assez rapide, et l'impact de Redis est donc moins visible.

L'amélioration serait probablement plus significative sur des requêtes plus lourdes ou dynamiques, impliquant des filtres, jointures, ou un traitement conditionnel côté backend.(cette partie à refaire avec un filtrage  ) 

![image](https://github.com/user-attachments/assets/74420b1f-71ab-49fc-b02b-cead8b3dd489)
----------------------------------------------
J'ai réalisé un deuxième test avec une requête plus lourde (filtrage et tri), mais la différence de temps entre la première exécution (avec MySQL) et la seconde (avec Redis) reste légère. Cela peut s’expliquer par le fait que la base de données ne contient que quelques lignes, ce qui rend l’exécution rapide même sans cache.

![image](https://github.com/user-attachments/assets/279efcd9-5d6c-4a79-af92-42f9ed6952ba)

# 3. CDN

- Documentez la mise en oeuvre du CDN dans le service Web


- Documentez les mesures de performances obtenues après cette modification. 
- Analysez les résultats obtenus. 

Un CDN permettrai en théorie d'améliorer les performance d'un site avec une réduction de la latence et du temps de chargement des pages. 
Il suffit d'ajout dans la zone dns, le cname donné par `Gcore` et adapter les chemins vers les ressources  static dans la page html et on devrait voire une amélioration des performance de la page après implémentation de celle-ci.

## Performance 

### Avant CDN 

Test sur WebPageTest:

![image](https://github.com/user-attachments/assets/c146cccc-f5a3-4bcb-9c55-bf9379a68d6d)

### Après CDN

Non implémenter

## Analyse des résultats

Après discussion avec plusieurs élèves, l'implémentation de celle-ci requérant l'introduction d'informations bancaire, nous n'avons pas voulu aller plus loin. 
 
# 4. Database

Citer et expliquer sur votre Wiki une solution pour améliorer les performances au niveau d'une DB? (une brève description et la présentation de l'un ou l'autre avantage, inconvenient, particularité, ... sont suffisants)


Par exemple celle ci:
<img src="../img/woody_cqrs.png" width="700" />


## L'indexation:

L'index d'un livre est une section qui associe de l'information à une page voire une ligne, le même principe peut s'appliquer aux base de données et elle permet justement de retrouver plus rapidement de l'information sans avoir à parcourir toute la table. Grace à une structure de donnée (l'index) associe une ou plusieures colonnes d'une tables.

### Avantages

- Requêtes select plus rapides
- Redeuction de la charge CPU

### Inconvenient

- L'index est prend elle meme de la place
- Inopérant à l'ajout de nouvelle information, demande de réécrire l'index

### Particularité

C'est une technique plsu utiliser dans les base de donnée style entrepot là où il est plus fréquent de faire des requetes select et donc plus optimal pour ce type de système et l'ecriture se fait aux heure creuse pas comme pour les base de données dites de production où l'ecriture est plsu récurente. 

On s'assure également de toujours trié cette table d'index pour de meilleures performances.


sources: [Article - Hackernoon](https://hackernoon.com/lang/fr/un-aperçu-de-l%27indexation-de-base-de-données-pour-les-débutants)
