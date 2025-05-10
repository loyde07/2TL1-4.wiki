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

## Réponses aux questions

###  Comment changer le type d'un node? 
- Il suffit d'utiliser la commande docker node promote/demote nom_du_node
promote va permettre comme son nom l'indique de promouvoir un node worker -> manager, tandis que demote lui c'est l'inverse il permettra à un node d'etre retrogradé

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

### Le service a été lancé sur un port spécifique.  Sur quel(s) VPS ce port est-il ouvert ? 

### Que se passe-t'il si vous stoppez un node ?  Et si vous aviez 'scalé' votre service à un seul replica et que vous stoppez le node sur lequel il tourne ?


# 3. DNS Round robin

Documentez la mise en oeuvre du Round Robin DNS, et montrez qu'il fonctionne en documentant les commandes ou manipulations de validation.   

# 4. Pour aller plus loin

Documentez vos recherches, manipulations et conclusions sur les trois points d'approfondissement proposés si vous les avez réalisés.  
## 4.1. Sécurité

## 4.2. Configuration (et secrets)

## 4.3 Woodytoys

