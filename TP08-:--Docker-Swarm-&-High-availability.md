# 1.  Publier une image Docker sur dockerHub

Documentez brièvement l'image que vous avez conçue et publiée sur le Docker Hub, ainsi que les vérifications effectuées pour valider son fonctionnement. 

![image](https://github.com/user-attachments/assets/15f498cf-59ed-45f2-9dc4-b3e86d0f0650)
- Création de l'image pour le serveur web 

![image](https://github.com/user-attachments/assets/7ffe758e-12ec-459b-8c83-117fe02efa43)
- Test du fonctionnement de la page en local avec le vps principal

![image](https://github.com/user-attachments/assets/6dfee82b-6506-42d9-b5c9-7cdb29074ff8)
- connexion et ajout de l'image builder dans le docker hub

![image](https://github.com/user-attachments/assets/b67e8f66-89ff-4d22-88d1-752a5fbb39cc)
- publication dans le docker hub du compte créer

![image](https://github.com/user-attachments/assets/3cea1bd0-f671-48db-9a43-a19c57f27fd1)
![image](https://github.com/user-attachments/assets/09a3dce1-79ce-467d-82e9-f708605c8424)

- pull de l'image docker du hub depuis un autre vps et fonctionnement de celle-ci depuis une autre adresse ip en local (celle de l'autre vps)

# 2. Mise en place de votre Swarm

Documentez ce que vous avez mis en place pour obtenir votre Swarm.  En particulier, faites, pour chaque configuration testée, un schéma qui représente votre service avec les différents noeuds du swarm, leurs rôles respectifs et les containers qu'ils font tourner.  Notez, après chaque manipulation, vos observations et les conclusions que vous en tirez.  


## Shéma du swarm

![Swarm drawio](https://github.com/user-attachments/assets/6087bca8-4331-4f3c-9d9b-4414bd257293)

## Implémentation

Pour commencer, j'ai d'abord définit le vps à l'adresse: `54.36.182.207` comme étant notre vps principale, celui qui va être le leader, où sera initialisé le swarm et donc le manager principal qu'on va renommé `main`

Après avoir initialisé le swarm on récupère le token manager pour les attribué à nos autres vps, on récupère la commande avec `docker swarm join-token manager` et on colle la commande reçu aux autres vps pour les nomé en tant que manager

![image](https://github.com/user-attachments/assets/527c3540-a719-46a0-9faa-b0a44ecf61d2)


Pour chaque manger je vais devoir faire en sortent d'autorise le par feu sur les ports 
2377, 4789 et 7946 pour assureer la commincation pour les differents nodes entre eux:

```
sudo ufw allow 2377
sudo ufw allow 7946
sudo ufw allow 4789
```


## Réponses aux questions

###  Comment changer le type d'un node? 
Il suffit d'utiliser la commande `docker node promote/demote nom_du_node`
- promote va permettre comme son nom l'indique de promouvoir un node (worker -> manager), 
- tandis que demote lui c'est l'inverse il permettra à un node d'être retrogradé (manager -> worker)

### Quelles commandes `docker node` sont disponibles, et lesquelles pourraient vous être utiles ?
 toutes les commandes pourrait m'etre utile çela dépend juste de mon utilisation de ce swarm que je vais vouloir créer et de ce que me demande le tp. Comme decrite par la commande en faisant `docker node` :

```
Commands:
  demote      Demote one or more nodes from manager in the swarm
  inspect     Display detailed information on one or more nodes
  ls          List nodes in the swarm
  promote     Promote one or more nodes to manager in the swarm
  ps          List tasks running on one or more nodes, defaults to current node
  rm          Remove one or more nodes from the swarm
  update      Update a node
```

par exemple:
-  je pourrais utiliser `demote, promote` pour donner des droits ou en défaire à des nodes.
- `inspect, ls et ps` pour vérifier des information ou me servir de logs. 
- `rm et update` pour mettre a jour ou retirer un node par erreur

### Après avoir lancé pour la première fois votre service, sur quels nodes ce service est-il exécuté?  Comment avez-vous obtenu la réponse ?

à ce stade, on a deux manager celui du VPS principale `main` et `hassanManager` quand on lance la commande pour créer le service et ses deux réplicas pour le `web`
```
docker service create --name web -p 8080:80 --replicas 2 mumu17/swarm:0.1
```

on peut voir à l'aide  des commandes 

- `docker service ls` qui va simplement listé les service actifs sur le swarm et son nombre de réplicats. Ici notamment on voit que le serveur web est actif, qu'il possède deux réplicats et utilmise l'image créer au point 1.

- `docker service inspect --pretty nom_du_service` est lui très intéressant car il nous permet de voir la configuration du service et très interessant aussi de voir comment réagit le service en cas de panne
![image](https://github.com/user-attachments/assets/fd75a938-7f98-4335-8a7b-7e6860df18f3)

- `docker service ps nom_service` permet d'avoir une vue d'ensemble du service et de ses réplicats sur les differents nodes, par exemple ici on peut voire que le service web est répartit sur les deux nodes présent dans le swarm, on à ici 3 réplicat les deux premiers web1 et web2 dans hassanManager et web3 dans main.
 
![image](https://github.com/user-attachments/assets/6e60bb1f-c765-4d96-9a71-7b16b4aa3494)

On peut facilement confirmer la présence active de ses services en faisant docker ps directement dans le vps.

- manager main, on y retrouve web3:
![image](https://github.com/user-attachments/assets/a784fd85-3654-482a-b70b-18e06fb7f89e)

- manger hassanManger on y retrouve web1 et web2:
![image](https://github.com/user-attachments/assets/f231230b-35b2-4946-812f-c2948cae0999)


### Le service a été lancé sur un port spécifique.  Sur quel(s) VPS ce port est-il ouvert ? 

En inspectant la configuration du service créer on peut voir dans la section Port, que l'extérieur est ouvert au port 8080, que le trafic entrant est redirigé vers le port 80 et surtout que le mode de publication est sur ingress. 

d'après [le site de docker](https://docs.docker.com/engine/swarm/ingress/), ce mode fait en sorte que chaque node dans le swarm accepte les connections venant du port publiés pour tout les services qui sont en cours dans le swarm, même si il n'y a pas de tache en cours dans le node.

pour tout les node qui utilisent un service en mode ingress on doit faire en sorte que les port 7946 et 4789 soient ouvertes

En somme, cela veut dire que le port est publié sur touts les vps du swarm, même ceux qui ne font pas tourner le conteneur du service.

![image](https://github.com/user-attachments/assets/ce18f93c-9af5-45f2-bd39-9cbc77df4823)

### Que se passe-t'il si vous stoppez un node ?  Et si vous aviez 'scalé' votre service à un seul replica et que vous stoppez le node sur lequel il tourne ?

1. Redeploiement : 

Quand j'ai stopé le node main, tout les replicas autrefois contenu dans ce node sont allé dans dans hassanManger ,ils ont été redéployés ailleurs dans les autres nodes.

![image](https://github.com/user-attachments/assets/5063855f-516d-4c0d-a7ef-a334a70fa7db)
- Les trois replicas ont le status running dans hassanManager après avoir éteint main.

![image](https://github.com/user-attachments/assets/ff906693-5fad-40cf-ace7-f6d4210792a0)
- puis quand je rallume main et que j'éteint hassanManager puis je le réactive. Ils restent dans main et ne se répartissent pas comme avant. à savoir que le service à été initialement créer dans hassanManager.

2. Service indisponible

Maintenant quand je fais passer le nombre de replicas à 1 et que je stop le node qui possède ce service à savoir hassanManger

![image](https://github.com/user-attachments/assets/6e37006a-6794-44f3-84f4-73630f05970f)

Ce qu'il se passe c'est que le service devient indisponible et inexistant pire je ne peut plus utiliser le swarm à proprement parler.

![image](https://github.com/user-attachments/assets/06047ab3-e7fc-43be-a822-4275cbf42a3d)

Ce qu'on voit ici est la conséquence de la `règle de quorum`, le swarm bloque les opération de gestion de swarm quand la majorité est en panne. Ici on à 1/2 node qui sont actif ce qui provoque ses erreurs car il ne peut pas élire de leader 

Il est intéressant ici de lancer la commande docker ps dans le main, ce qu'on voit ici c'est que malgré que le swarm soit gelé le container lui tourne toujours dans main:

![image](https://github.com/user-attachments/assets/95bebd00-0fa3-4e7d-8dca-79bc01e8faa0)


# 3. DNS Round robin

Nous avons mis en place le DNS en round-robin en ajoutant les trois adresses IP de nos VPS dans le fichier de zone de BIND9, toutes associées au même nom de domaine l1-4.ephec-ti.be .

![image](https://github.com/user-attachments/assets/d0f37e37-a55c-467c-bda6-39d1993f2e15)

Pour valider le fonctionnement du round-robin, on commence par exécuter la commande dig afin de vérifier que les trois adresses IP sont bien renvoyées.

![image](https://github.com/user-attachments/assets/94ba65d7-6c0e-46f9-9045-90103d9b809b)

Documentez la mise en oeuvre du Round Robin DNS, et montrez qu'il fonctionne en documentant les commandes ou manipulations de validation.   

# 4. Pour aller plus loin

Documentez vos recherches, manipulations et conclusions sur les trois points d'approfondissement proposés si vous les avez réalisés.  
## 4.1. Sécurité
J'ai créé un service Docker Swarm nommé secure-nginx avec 3 réplicas, connectés à un réseau overlay chiffré.

![image](https://github.com/user-attachments/assets/e9696c5e-327c-4e30-a707-8f0d9856f227)

![image](https://github.com/user-attachments/assets/505bd8ef-ede7-40db-a1dd-72cd92aa88c5)
on voit que les 3 réplicas ont été déployés automatiquement par Docker Swarm.Cela montre que Docker répartit les tâches selon les ressources disponibles.:

* 2 conteneurs sont sur le nœud hassanManager

* 1 conteneur est sur le nœud main
## 4.2. Configuration (et secrets)

## 4.3 Woodytoys

