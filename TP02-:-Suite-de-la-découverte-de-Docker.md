
#### Noms des auteurs :  
- Diallo Alhssanesanée
- Bouziani Rajae
- Mayala-Luneko Loyde

#### Date de réalisation :
- 23/02/2025

## 1. Les volumes Docker

Documentez les commandes importantes de cette section. 

---

### La commande `bind mount` : 


`docker run -d \
		--name web \
		--mount type=bind,source="$(pwd)"/src,target=/app nginx`

- `docker run` : permet de lancer un conteneur Docker 
- `-d` : Détache le conteneur et l'exécute en mode arrière-plan (démon). Cela permet à la commande docker run de ne pas bloquer ton terminal.
- `--name web` : permet de nommer le conteneur ici "web"
- `--mount type=bind,source="$(pwd)"/src,target=/app nginx` : spécifie que c'est bind mount, que le répertoire est dans le système de hôte dans le conteneur et donc permet au conteneur d'accéder aux fichiers de l'hôte en temps réel, et toutes les modifications dans ce répertoire seront immédiatement visibles dans le conteneur et vice versa.
![Capture d'écran 2025-02-23 192245](https://github.com/user-attachments/assets/6668a95c-5438-42da-87e0-e3a8055be9d3)


### La commande `volume docker` : 

`docker run  -p 80:80 \
			--name web-volume \
			--mount source=mon-volume,target=/usr/share/nginx/html/ \
			custom-nginx`

- ´docker run´ : commande pour lancer un conteneur Docker 
- `-p 80:80` : Cela signifie que le port 80 de ton hôte (ordinateur) est mappé sur le port 80 du conteneur
(donc accessible sur le navigateur à l'adresse http://localhost:80)
- `--name web-volume`: permet de nommer le conteneur ici "web-volume"
- `--mount source=mon-volume,target=/usr/share/nginx/html/` : 
"source=mon-volume" : Il s'agit du nom du volume Docker que tu utilises donc "mon-volume" est un volume que Docker gère 
"target=/usr/share/nginx/html/" : c'estl'endroit dans le conteneur où le volume mon-volume sera monté.
"custom-nginx" : Il s'agit du nom de l'image Docker que tu utilises pour créer ton conteneur (donc fait référence à l'image personnalisée de Nginx)

![Capture d'écran 2025-02-23 193353](https://github.com/user-attachments/assets/6c347450-d74d-4a86-8298-a4a3b60ca223)

Résultat : 
![Capture d'écran 2025-02-23 194955](https://github.com/user-attachments/assets/e511e14a-fc37-4c88-a83b-64fc9ef57770)

- La même commande avec une nuance : 
`docker run  -p 81:80 \
			--name web-volume \
		--mount source=mon-volume,target=/usr/share/nginx/html/ \
			custom-nginx`

- `-p 81:80` : : Dans ce cas, le port 80 du conteneur est mappé au port 81 de l'hôte ce qui veut dire que tu peux accéder au serveur web Nginx du deuxième conteneur via http://localhost:81 sur ton navigateur.

![Capture d'écran 2025-02-23 194923](https://github.com/user-attachments/assets/b7aa7749-a112-4045-93f1-f2406409b0eb)

Résultat: 
![Capture d'écran 2025-02-23 195030](https://github.com/user-attachments/assets/65e6e943-a15b-45b7-8ec7-ed25196f29b5)


`docker volume inspect mon-volume` : cette commande permet d'obtenir des informations beaucoup plus détaillées sur un volume Docker tels que la date et l'heure de la création du volume, le nom du volume Docker, le type de driver utilise (le driver définit comment et où le volume docker est stocké) ou encore les labels associées au volume Docker (c'est-à-dire les metadonnées à ajouter pour décrire ou organiser le docker)

![Capture d'écran 2025-02-23 193613](https://github.com/user-attachments/assets/f8272e79-f1f2-4425-b093-9ddfcdf881cf)


Quelles sont les différences entre les deux types de volumes utilisés ici ?  Dans quel cas utiliser l'un plutôt que l'autre? 

Le type de volume `bind mount` permet de partager les fichiers entre mon ordinateur (donc l'hôte) et le conteneur, c'est-à-dire que si je modifie un dossier sur mon ordinateur les modifications seront directement visibles dans le conteneur, et inversement. Les données sont stockées dans un dossier de l'ordinateur (hôte).
En revanche, dans le `volume docker`, les données sont stockées dans un espace contrôlé par Docker et non directement sur l'ordinateur. Le volume Docker est un espace Docker pour partager des données entre des conteneurs. Le docker assume la gestion du volume. Le volume docker est plus sécurisée que le bind mount.

Il est mieux d'utiliser le bind mount dans le partage des fichiers entre ton ordinateur et le conteneur alors que le volume docker est mieux de l'utiliser si tu veux, par exemple, partager des données entre plusieurs conteneurs en toute sécurité. 

---

## 2. Les réseaux Docker

Documentez les commandes importantes de cette section. 
### 2.1. Réseau par défaut

1.  Quelles sont les interfaces réseau et adresses IP de chaque container? Vous pouvez trouvez cette information soit depuis l'hôte avec un ```docker inspect```(cfr TP1), soit depuis le container lui-même.  Note dans ce dernier cas : Si la commande ```ip addr```n'est pas disponible, installez le package ```iproute2```. 
2. Les containers peuvent-ils se joindre via ```ping``` ? 
3. Les containers ont-ils accès à Internet ? 
4. Est-ce une bonne idée d'utiliser ce réseau par défaut?  Quels en sont les avantages et les inconvénients ?  

### 2.2. Réseaux définis par l'utilisateur 

1. Le nouveau container ajouté sur le réseau ```my-net``` peut-il contacter les deux précédents (liés au réseau bridge par défaut)?  A-t-il accès à Internet?
2. Quels sont les différences entre ce nouveau réseau et le bridge par défaut?  Quels en sont les avantages et inconvénients ? 

## 3. Docker-compose

1. Qu'avez-vous observé lors de cette première expérience avec Docker Compose ?  Faites un court bilan sur base de screenshots. 
2. Documentez les commandes importantes. 

## 4. Exercices récapitulatifs

### 4.1. Mise en application simple

 Votre infrastructure est-elle conforme à ce qui était attendu?  Comment avez-vous pu la valider?  Donnez les commandes utilisées et illustrez le résultat par des screenshots. 

### 4.2. Exemple du cours théorique

1. Dans cette infrastructure, comment les données sont-elles partagées?  Via des Bind Mounts ou des Volumes?  Pourquoi ? 
2. Quels sont les spécificités de chaque container? 
3. Une fois démarrée, l'infrastructure est-elle conforme à ce qui était attendu?  Comment avez-vous pu la valider?  Donnez les commandes utilisées et illustrez le résultat par des screenshots. 


### 4.3. Exemple du tutoriel Docker

1. Quelles sont vos observations suite à la réalisation de ce tutoriel ? 
2. Sur quelle base les containers sont-ils lancés ? 
3. Qu'avez-vous appris de nouveau ? 

