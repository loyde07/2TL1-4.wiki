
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


### Quelles sont les différences entre les deux types de volumes utilisés ici ?  Dans quel cas utiliser l'un plutôt que l'autre? 

Le type de volume `bind mount` permet de partager les fichiers entre mon ordinateur (donc l'hôte) et le conteneur, c'est-à-dire que si je modifie un dossier sur mon ordinateur les modifications seront directement visibles dans le conteneur, et inversement. Les données sont stockées dans un dossier de l'ordinateur (hôte).
En revanche, dans le `volume docker`, les données sont stockées dans un espace contrôlé par Docker et non directement sur l'ordinateur. Le volume Docker est un espace Docker pour partager des données entre des conteneurs. Le docker assume la gestion du volume. Le volume docker est plus sécurisée que le bind mount.

Il est mieux d'utiliser le bind mount dans le partage des fichiers entre ton ordinateur et le conteneur alors que le volume docker est mieux de l'utiliser si tu veux, par exemple, partager des données entre plusieurs conteneurs en toute sécurité. 

---

## 2. Les réseaux Docker

Documentez les commandes importantes de cette section. 
### 2.1. Réseau par défaut

1. analyse des interfaces et des adresses IP des containers `web-volume` et `web-volume-2` :
  
- web-volume :
- ![image](https://github.com/user-attachments/assets/11df76ca-9aa4-421b-86ac-7358800e28cd)

- web-volume-2 : 
- ![image](https://github.com/user-attachments/assets/d7eef160-a281-4917-b212-30800410c0bd)


1. **GATEWAY : 172.17.0.1**  
   La passerelle (gateway) par défaut pour le réseau Docker bridge est généralement `172.17.0.1`, qui est l'adresse IP du conteneur hôte Docker. C'est par cette passerelle que les containers peuvent accéder à l'extérieur de leur réseau Docker (par exemple, Internet).

2. **IP des containers `web` et `web2` : 172.17.0.2 et 172.17.0.3**  
   Les adresses IP des containers `web` et `web2` sont attribuées dans le sous-réseau `172.17.0.0/16` (qui est le réseau par défaut pour Docker en mode bridge). Ces adresses IP permettent aux containers de communiquer entre eux au sein de ce réseau. 

   - **Container `web`** : Il a l'adresse IP `172.17.0.2`.
   - **Container `web2`** : Il a l'adresse IP `172.17.0.3`.

   Ces containers peuvent se joindre entre eux en utilisant leurs adresses IP respectives, et s'ils ont accès à Internet, ils passeront par la passerelle `172.17.0.1`.
  
- ping vers web-volume-2 depuis web
- ![image](https://github.com/user-attachments/assets/b79d278e-7486-490d-bc18-cc9b5597879f)

- ping vers web-volume depuis web2 
- ![image](https://github.com/user-attachments/assets/3fc7d201-8ef7-42d3-8c47-373e1ab52e30)

3. Les containers ont-ils accès à Internet ? 

Non seulement le container a accès à Internet, mais il peut également résoudre les noms de domaine.

- ping vers internet `ping google.com`: 
- ![image](https://github.com/user-attachments/assets/2f93d3d3-94a0-4936-b2a0-263eb749ca08)

4. Est-ce une bonne idée d'utiliser ce réseau par défaut?  Quels en sont les avantages et les inconvénients ?  

    Le réseau `bridge` (le réseau par défaut) est bien pour des cas simples ou des tests rapides, mais au besoin d'une gestion plus avancée des réseaux (comme pour des applications qui nécessitent une communication complexe entre plusieurs containers ou un contrôle plus précis sur les adresses IP), il serait préférable de créer un réseau personnalisé.

#### Avantages :
    - simplicité: réseau bridge définit par défaut
    - accès à internet : containers utilise la Nat de l'hôte leur permettant un accès à internet

#### Inconvénients :
    - pas de personnalisation avancée
    - limite la possibilité de communiqué via le nom des containers si ils sont connectés par le réseau `bridge`

### 2.2. Réseaux définis par l'utilisateur 

1. Le nouveau container ajouté sur le réseau ```my-net``` peut-il contacter les deux précédents (liés au réseau bridge par défaut)?  A-t-il accès à Internet?

Ce nouveau container se trouvant naturellement dans un autre réseau `my-net` que celui des autres `bridge` la connexion entre elles ne peut s'établir. 
Un container sur my-net ne peut pas contacter ceux sur bridge sauf si on les connectent tous à my-net ou configure un pont entre les réseaux. Il a accès à Internet, sauf si my-net a été défini comme réseau interne.

- ![image](https://github.com/user-attachments/assets/c2a8b523-4128-4e7f-9160-4c5a5bc99b48)

2. Quels sont les différences entre ce nouveau réseau et le bridge par défaut?  Quels en sont les avantages et inconvénients ? 

![image](https://github.com/user-attachments/assets/88ddab9d-e1e7-4081-8ded-7fec01204915)

##### Résolution DNS et communication entre containers
- Dans my-net (réseau utilisateur), Docker assure une résolution DNS automatique.

  - Tu peux contacter les containers par leur nom directement (ping web-my-net).
  - Chaque container se voit attribuer un nom DNS géré par Docker.

- Dans le réseau bridge par défaut, ce n'est pas le cas :

  - Les containers ne peuvent pas se contacter par leur nom (sauf si tu utilises --link, mais c'est obsolète).
  - Il faut utiliser les adresses IP manuellement ou exposer des ports.

##### Isolation et Sécurité

- Réseaux utilisateur (my-net) offrent plus de contrôle et d'isolation

  - Chaque réseau personnalisé est isolé des autres par défaut.
  - Un container sur my-net ne voit pas les containers du réseau bridge, sauf si on configure une passerelle.

- Le réseau bridge par défaut est moins sécurisé

  - Tous les containers attachés au bridge par défaut peuvent communiquer sans restriction.

##### Gestion des IP et sous-réseaux

- Dans un réseau utilisateur (my-net), tu peux définir ton propre sous-réseau (ex: `docker network create --subnet=192.168.1.0/24 my-net`). Cela permet un meilleur contrôle sur les adresses IP et l’architecture réseau.

-  Le réseau bridge par défaut est géré automatiquement par Docker.
  - Il utilise la plage 172.17.0.0/16 sans contrôle utilisateur.
  - Les adresses sont attribuées dynamiquement, ce qui peut poser problème si tu veux une IP statique.

##### Accès à Internet

-  Dans my-net, Internet fonctionne tant qu’il n’est pas créé avec --internal

  - Vérifiable avec docker network inspect my-net.

-  Le réseau bridge a accès à Internet par défaut, sauf si modifié manuellement.

## 3. Docker-compose

1. **Création automatique des objets Docker**  
   - En exécutant `docker-compose up -d`, Docker a créé et lancé automatiquement les deux containers (`web1` et `web2`), le réseau `my-net` et le volume `web-volume`.  
   - Les noms des objets ont été préfixés par le nom de l’infrastructure (`tp2-web1-1`, `tp2-web2-1`).

   - ![image](https://github.com/user-attachments/assets/04a04457-5f71-4242-9487-500a14327325)


2. **Réseau et communication**  
   - Les deux containers étaient bien connectés au réseau `tp2_my-net` (subnet `10.0.1.0/24`).  
   - En effectuant un `docker network inspect my-net`, nous avons pu récupérer leurs adresses IP respectives.  
   - ![image](https://github.com/user-attachments/assets/ff9532ee-e21a-4fcc-8074-8a51475c119b)
   - Le test de **ping par adresse IP** entre les containers a bien fonctionné. 
   - ping web1 vers adresse ip de web2 : ![image](https://github.com/user-attachments/assets/b558b1be-936e-436d-9c54-c26ce06308e2)
   - ping web2 vers adresse ip de web1 : ![image](https://github.com/user-attachments/assets/0db69bd2-0187-4e9d-872f-4410116114ab)
   - **Ping par nom de container** a aussi fonctionné grâce à la résolution DNS interne de Docker.
   - ping container web1 vers container web2 : ![image](https://github.com/user-attachments/assets/e0813073-d027-4296-b8fd-699c06473e1f)
   - ping container web2 vers container web1 : ![image](https://github.com/user-attachments/assets/4334e730-b37b-4676-9669-30483e4485af)


3. **Accessibilité des serveurs Web**  
   - Le navigateur a bien affiché les pages HTML en accédant à `http://localhost:80` et `http://localhost:81`, prouvant que le mapping de ports était correct.  
   - ![image](https://github.com/user-attachments/assets/0d43f50a-51c7-43b3-b2d6-97d6fea04f8e)

   - La modification du contenu HTML dans `web-volume` a immédiatement impacté l’affichage des pages, montrant le bon fonctionnement du volume partagé.
   - ![image](https://github.com/user-attachments/assets/42e650a2-6969-48cf-9731-3faa072cfad5)
   - ![image](https://github.com/user-attachments/assets/52514a5c-d77d-4287-8c35-7eeafd38f3c5)


4. **Arrêt et suppression de l’infrastructure**  
   - La commande `docker-compose down` a bien supprimé les containers et le réseau, mais **le volume `web-volume` a été conservé** (comportement normal pour ne pas perdre les données persistantes).  
   - ![image](https://github.com/user-attachments/assets/a7468fc2-c8b8-40d5-9497-6c85962811bf)


### **Conclusion**  
L’utilisation de Docker-Compose simplifie énormément la gestion des containers en permettant une **définition unique et cohérente** de l’infrastructure.  
Le réseau personnalisé (`tp2-my-net`) offre un meilleur contrôle que le réseau bridge par défaut, notamment avec une résolution DNS automatique.  
L’usage d’un **volume partagé** facilite la gestion des fichiers entre les services.  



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

