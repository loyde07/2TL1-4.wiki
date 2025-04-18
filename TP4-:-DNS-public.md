# TP4 : Mise en place et sécurisation du DNS public

## 1. Installation et configuration de Bind en tant que serveur autoritaire sur un VPS

### Mise en place de l’environnement de travail

**Organisation du VPS**  
L’organisation du VPS repose sur une structure claire et modulaire : chaque service est déployé dans un répertoire dédié, sous le chemin `/home/user/services`. Cette organisation facilite la maintenance et l’identification rapide des composants du système.

**Repository GitHub et Wiki**  
Le repository GitHub du projet regroupera le code source et les fichiers de configuration pour l’ensemble des services. Le wiki associé sera structuré par TP : chaque page détaillera les étapes de mise en place du service concerné, les commandes utilisées, les configurations appliquées ainsi que des captures d’écran ou extraits de fichiers pertinents. Cela permettra d’assurer une traçabilité claire du travail réalisé en groupe et de centraliser la documentation technique.

**Méthode de configuration**  
Pour gérer les configurations, nous avons adopté une approche basée sur des fichiers `docker-compose.yaml` et des fichiers d’environnement `.env`, propres à chaque service. Cette méthode permet de versionner facilement les configurations, de les répliquer rapidement sur un autre VPS si nécessaire, et de rendre chaque service indépendant et isolé dans son propre conteneur. De plus, les certificats SSL, et volumes de données sont montés en tant que volumes externes, pour plus de clarté et de persistance.

**Nom de domaine**  
Le groupe dispose d’un sous-domaine propre : `/l1-4.ephec-ti.be`. Chaque service sera accessible via un sous-domaine spécifique. Les enregistrements DNS sont configurés en conséquence sur le serveur DNS du groupe, permettant à chaque service d’être correctement routé. À terme, cette organisation facilitera l’extension du projet à d’autres services tout en conservant une architecture cohérente et évolutive.

---
# Mise en place du serveur DNS autoritaire avec Docker et Bind9

## 1.2.1 Premier test du conteneur

Dans cette section, nous allons mettre en place un serveur DNS autoritaire en utilisant Docker et l'image officielle de Bind9 fournie par l'Internet Systems Consortium (ISC).

### 1. Téléchargement et vérification de l'image Docker

Nous allons utiliser l'image officielle de Bind9 disponible sur Docker Hub. Avant de lancer le conteneur

On effectue la commande suivante pour récupérer l'image :

```bash
sudo docker pull ubuntu/bind9
```

Une fois l'image téléchargée, vérifiez sa présence en listant les images Docker disponibles :

```bash
sudo docker images
```
- ![image](https://github.com/user-attachments/assets/c17d605a-0f16-45dc-aa68-f0c7fc6eb119)

---

### 2. Lancement du conteneur Bind9

Nous allons maintenant démarrer un conteneur basé sur cette image, en mappant les ports DNS du conteneur sur ceux du VPS.

```bash
sudo docker run \
        -d \
        --name=dns \
        -p 53:53/udp \
        -p 53:53/tcp \
        ubuntu/bind9:9.18
```

#### Explication des options utilisées :
- `-d` : Exécute le conteneur en arrière-plan.
- `--name=dns` : Nomme le conteneur "dns" pour une gestion plus facile.
- `-p 53:53/udp` et `-p 53:53/tcp` : Mappe les ports DNS du conteneur sur ceux du VPS, permettant la résolution des requêtes DNS.

Vérifiez que le conteneur est bien en cours d'exécution :

```bash
sudo docker ps
```

Vous devriez voir une ligne indiquant que le conteneur `dns` est en cours d'exécution.
- ![image](https://github.com/user-attachments/assets/73e0af7a-5670-431a-95c9-4a0812b8997d)

---

### 3. Test du serveur Bind9

Maintenant que le serveur DNS est actif, nous allons tester son comportement en effectuant une requête DNS avec la commande `dig`.

dig n'étant pas insatller sur la machine j'ai du effectuer la commande suivante :

```bash 
sudo apt update && sudo apt install -y dnsutils
```

```bash
dig @localhost www.google.com
````

#### Analyse des résultats obtenus

Observez la réponse retournée par Bind9 : 
- ![image](https://github.com/user-attachments/assets/92047a83-009b-460a-93dc-9fddc6fb04e2)

**Réponse valide avec une adresse IP** : Cela signifie que le serveur Bind agit en tant que résolveur récursif et est capable d'obtenir l'adresse IP de `www.google.com`. Cependant, comme notre objectif est de configurer un serveur **autoritaire**, nous devrons adapter la configuration pour qu'il ne réponde qu'aux requêtes concernant les zones qu'il gère.

## 1.2.2 Configuration du mode autoritaire

Nous allons maintenant configurer Bind9 pour qu’il se comporte comme un **serveur DNS autoritaire** uniquement.

### Objectifs de la configuration :

1. Interdiction de la récursion et de la mise en cache
2. Accepter les requêtes depuis tout l’Internet
3. Définir le serveur comme maître pour la zone

### configuration `named.conf`

```bash
options {
  directory "/var/cache/bind";
  version "not currently available";
  allow-query { any; };
  allow-query-cache { none; };
  recursion no;
};

zone "l1-4.ephec-ti.be." {
  type master;
  file "/etc/bind/l1-4.zone";
  allow-transfer { none; };
};
```

- **Interdiction de la récursion et cache** : `recursion no;` et `allow-query-cache { none; };`
- **Ouverture à Internet** : `allow-query { any; };`
- **Zone maître** : `type master;` avec le fichier de zone spécifié

### Pourquoi interdit-on la récursion ?
Pour éviter que notre serveur soit utilisé pour effectuer des résolutions de noms génériques (ce rôle est réservé aux résolveurs récursifs). Cela réduit la surface d’attaque et les abus (par exemple DDoS via amplification).

### Faut-il configurer une zone inverse ?

- **Non**, à ce stade définir une zone inverse n'est pas nécessaire au fonctionnement du DNS. Il pourrait s'avérer utile plus tard pour d'autre service 
 tel que pour le record MX.

---

### Création du fichier de zone

je crée le fichier de zone l1-4.zone :

```bash
$TTL 3600
@   IN  SOA ns1.l1-4.ephec-ti.be. admin.votre-zone.ephec-ti.be. (
        2025040301 ; serial
        3600       ; refresh
        1800       ; retry
        1209600    ; expire
        3600 )     ; minimum

    IN  NS   ns1.l1-4.ephec-ti.be.
ns1 IN  A    54.36.180.21
www IN  A    54.36.180.21
mail IN  A   54.36.180.21
```

N'oubliez **pas d'incrémenter le serial** à chaque modification !

---

### Lancement du conteneur avec les fichiers de configuration montés

```bash
sudo docker run \
        -d \
        --name=dns \
        -p 53:53/udp \
        -p 53:53/tcp \
        --mount type=bind,source=$(pwd)/named.conf,target=/etc/bind/named.conf \
        --mount type=bind,source=$(pwd)/l1-4.zone,target=/etc/bind/l1-4.zone \
        ubuntu/bind9
```

---

### Validation

1. **Tester avec `dig`** :
   - `dig @localhost www.google.com` → échoue (plus de résolution récursive)
   - ![image](https://github.com/user-attachments/assets/8c596b46-0227-4a8e-9d8d-0276a2a9df57)

   - `dig @localhost www.l1-4.ephec-ti.be` → répond avec l'IP de votre VPS
   - ![image](https://github.com/user-attachments/assets/0ab89d9e-63a5-46d6-b5d5-f182b65ef2a5)


2. **Déboguer si nécessaire** :
   - Vérifier les ports : `sudo netstat -tulnp | grep :53`
   - Entrer dans le conteneur : `docker exec -it dns /bin/bash`
   - Valider les fichiers :
     - `named-checkconf /etc/bind/named.conf`
     - `named-checkzone l1-4.ephec-ti.be /etc/bind/l1-4.zone`

## 1.2.3 Construction d'une image pour votre serveur autoritaire

#### Objectif :
Le but de cette étape est de créer une image Docker personnalisée qui inclut ta configuration DNS autoritaire, afin de rendre ta configuration réutilisable. Une fois l'image construite, tu pourras déployer facilement ton serveur DNS autoritaire sur d'autres hôtes ou dans d'autres environnements.

---

###  **1. Création du Dockerfile**

Un `Dockerfile` est un fichier texte contenant les instructions nécessaires à Docker pour créer une image personnalisée. Pour ton serveur DNS, voici dans notre cas, le `Dockerfile` utilisé :

```dockerfile
# Utiliser l'image de base officielle Bind9
FROM ubuntu/bind9

# Ajouter les fichiers de configuration et de zone au conteneur
ADD named.conf /etc/bind/named.conf
ADD l1-4.zone /etc/bind/<your-zone>.zone

# Mettre à jour les permissions pour que l'utilisateur 'bind' ait accès aux fichiers
RUN chown -R bind:bind /etc/bind/

# Démarrer Bind en redirigeant les logs vers stderr pour que Docker les collecte
CMD ["/usr/sbin/named", "-g", "-c", "/etc/bind/named.conf", "-u", "bind"]
```
###  **2. Création de l'image Docker**

Maintenant que nous avons notre `Dockerfile`, la prochaine étape consiste à **créer l'image Docker**. :

1. On place le `Dockerfile` dans le répertoire contenant les fichiers `named.conf` et `l1-4.zone`.
2. On Exécute la commande suivante dans le terminal pour créer l'image Docker :

```bash
sudo docker build -t my-dns-server .
```

###  **3. Test de l'image Docker**

Une fois l'image créée, Nous pouvons la tester en la démarrant comme un conteneur.

```bash
sudo docker run -d --name=dns -p 53:53/udp -p 53:53/tcp my-dns-server
```

Cela va démarrer un conteneur basé sur l'image `my-dns-server` en arrière-plan, avec les ports 53 mappés pour permettre l'accès au service DNS.

On peux vérifier que le conteneur fonctionne en utilisant :

```bash
sudo docker ps
```
 ![image](https://github.com/user-attachments/assets/e042d187-9ddf-4150-a423-904e55e32f15)

---

###  **4. Vérification du bon fonctionnement**

Teste le serveur DNS autoritaire en envoyant des requêtes `dig` à ton conteneur :

```bash
dig @localhost www.l1-4.ephec-ti.be
```

![image](https://github.com/user-attachments/assets/4a9331e2-b0b5-4ea7-b014-fff9ecece772)


## 1.3. Délégation de la zone

Pour la délégation de la zone vers le domaine parent `ephec-ti.be`, les RR à envoyer sont :

```bash
l1-4    IN    NS    ns.l1-4.ephec-ti.be. 
ns.l1-4 IN    A     1.2.3.4
```
- ![image](https://github.com/user-attachments/assets/efaaa237-b107-4d42-af05-fb032a06a21c)

- ![image](https://github.com/user-attachments/assets/ae1fab21-dc18-4a8c-8322-4d2a8562b83c)


## 1.4. Validation du serveur autoritaire
---

### Validation de la zone DNS avec Zonemaster

**1. État de validation Zonemaster**

![image](https://github.com/user-attachments/assets/c987944e-e4dc-4a64-9ae4-b6009ca19b5a)

**2. Interprétation des résultats de test**

- **Délégation** : Une erreur indique qu’il n’y a pas un nombre suffisant de serveurs de noms. Il est généralement recommandé d’avoir au moins deux serveurs NS pour assurer la redondance. Les autres messages sont informatifs et confirment que les bases (SOA, autorité, absence de CNAME, etc.) sont bien configurées.

![image](https://github.com/user-attachments/assets/005f0b10-9189-4c65-8017-9ecb33161448)


- **Adresse** : Une note signale un manque de cohérence entre l’adresse IP du serveur de noms et son enregistrement PTR (reverse DNS). Ce n’est pas bloquant, mais cela peut poser problème pour des services comme le mail.

![image](https://github.com/user-attachments/assets/27453639-43d6-4797-b21e-ce6d9ed07d45)

- **Connectivité** : Deux avertissements sont liés au manque de diversité des ASN et des préfixes IP, ce qui signifie que le serveur DNS est hébergé sur une seule infrastructure (ici OVH). Cela limite la résilience du service mais est courant pour les petits projets.

![image](https://github.com/user-attachments/assets/4912acd4-2495-4752-b7c5-4ade538c338e)


- **DNSSEC** : Un avertissement souligne l’absence de chaîne de confiance complète : la zone enfant contient un enregistrement DNSKEY mais il n’y a pas de DS dans la zone parente. Cela veut dire que la signature DNSSEC n’est pas encore complètement valide à l’échelle d’internet. Ce qui est normal étant donné que cela n'est pas pris en charge par le fournisseur OVH.

![image](https://github.com/user-attachments/assets/5e9bac72-1add-4385-ade9-2b7ae54acaa6)

- **Zone** : La présence d’un enregistrement MX et d’un enregistrement SPF est notée, ce qui est essentiel pour le bon fonctionnement du mail.

![image](https://github.com/user-attachments/assets/f04d2779-1b7f-4c9c-8764-5a9e4bce6307)

**3. Bilan et améliorations possibles**

Le principal point bloquant identifié est l’absence d’un second serveur de noms. Une des améliorations amélioration serait d’ajouter un serveur NS secondaire dans la zone DNS . 
 
Autre amélioration : le reverse DNS (`PTR`) de l’adresse IP du serveur devrait pointer vers `ns.l1-4.ephec-ti.be`, et non vers son nom par défaut `vps-75f0021f.vps.ovh.net.`. Cette correction se fait depuis l’espace client de l’hébergeur OVH, en configurant manuellement le reverse DNS. Cela renforcera la fiabilité du service mail (de nombreux serveurs refuseront des mails envoyés depuis des IPs sans reverse DNS cohérent).

---

## 1.5. Pour aller plus loin [facultatif]

Si vous avez mis en place un des bonus proposés, documentez votre travail ici. 

#  2. Sécurisation DNSSEC

### Objectif

Assurer l’authenticité et l’intégrité des données DNS transmises par le serveur grâce aux signatures numériques (`RRSIG`) et à la publication de clés publiques (`DNSKEY`).

### 2.1 Génération des clés et signature de la zone

#### Modifications à apporter

Voici le contenu du fichier `named.conf` mis à jour pour activer DNSSEC :

```bash
options {
  directory "/var/cache/bind";
  version "not currently available";
  allow-query { any; };
  allow-query-cache { none; };
  recursion no;
};

zone "l1-4.ephec-ti.be." {
  type master;
  file "/etc/bind/l1-4.zone";
  allow-transfer { none; };
  inline-signing yes;
  dnssec-policy default;
};
```

#### Prérequis

Le dossier contenant le fichier de zone (`/etc/bind/`) doit être accessible en écriture par Bind :

```bash
sudo chown -R bind:bind /etc/bind
```
Ceci est normalement déja configurer dans le Dockerfile.

###  Redémarrage et vérification du DNS

1. **Construction et lancement de l'image Docker** :

```
docker build -t bind-dnssec .
docker run -d --name dnssec -p 53:53/udp -p 53:53/tcp bind-dnssec
```

2. **Connexion au conteneur et vérification** :

```bash
docker exec -it dnssec /bin/bash
cd /etc/bind/
ls
```

On devrait y voir :
- `l1-4.zone.signed`
- Des fichiers `K*.private` et `K*.key` (clés DNSSEC)

![image](https://github.com/user-attachments/assets/5d49c1cf-d080-4ff9-a859-54af780baa63)

3. **Tests de validation** :
- ```dig @localhost DNSKEY l1-4.ephec-ti.be.``` .Cette commande interroge le serveur DNS local pour obtenir la clé publique de la zone l1-4.ephec-ti.be.

![image](https://github.com/user-attachments/assets/4504d381-3688-4113-b4ee-dd7b4e0d16e7)
Conclusion : La zone contient bien une clé publique DNSKEY, nécessaire pour DNSSEC.

- ```dig @localhost RRSIG l1-4.ephec-ti.be.```. Cette commande récupère les signatures numériques (RRSIG) associées aux enregistrements DNS.
![image](https://github.com/user-attachments/assets/1261e236-8f37-4271-9b2c-f1d5b5063974)
Conclusion : toutes les entrées importantes de ta zone (SOA, NS, DNSKEY, etc.) sont correctement signées, preuve que DNSSEC est activé et fonctionnel.

## 2.2. Validation de la clé publique via la zone parente (DNSSEC)

Pour garantir l’**authenticité de la clé publique** DNSSEC publiée dans notre serveur DNS, une **chaîne de confiance** doit être mise en place. Cela se fait grâce à un **enregistrement DS** (Delegation Signer) inséré dans la zone **parente**.

Dans notre cas :  
- **Zone DNS signée** : `l1-4.ephec-ti.be`  
- **Zone parente** : `ephec-ti.be` (gérée par le professeur)

---

### Étapes de génération du record DS

#### 1. 🔍 Localiser le fichier contenant la clé KSK

Bind génère automatiquement plusieurs fichiers de clés dans le répertoire de configuration de la zone. La **KSK (Key Signing Key)** est identifiable par son nom:

```bash
ls /etc/bind | grep 'K.*\.key'
```
- ![image](https://github.com/user-attachments/assets/26cc7b61-fdd1-492e-9abf-2416bc35cfaf)

Si les clés ne sont pas générées automatiquement, on peux essayer de les créer manuellement avec la commande suivante à l'intérieur du conteneur Docker :

```bash
dnssec-keygen -a RSASHA1 -b 2048 -n ZONE l1-4.ephec-ti
```

---

#### 2. 🛠 Générer le record DS avec `dnssec-dsfromkey`

Utilise l’outil suivant sur le fichier `.key` de la **KSK** :

```bash
dnssec-dsfromkey /etc/bind/Kl1-4.ephec-ti.be.+013+54896.key
```

Résultat:

```
l1-4.ephec-ti.be. IN DS 7746 5 2 D1937B1E9E6032E78B3915D05102AA1A87CDC18EED0BD4F37F54914D66C62AF7
```

>  **Note** : Le `60841` est l’identifiant de clé (Key ID), `5` est l’algorithme, et `2` est le type de hash (SHA-256).


### 2.3. Tester la sécurisation d'une zone DNS

#### 1. Vérification via des outils en ligne

#####  [[DNSSEC Analyzer (Verisign Labs)](https://dnssec-analyzer.verisignlabs.com/)](https://dnssec-analyzer.verisignlabs.com/)

- Permet d’analyser l’ensemble de la chaîne de confiance DNSSEC et d'afficher les éventuelles erreurs de configuration.
- Dans notre cas, l’analyse renvoie tout en **vert**, sauf le **DS record manquant** dans la zone parente `ephec-ti.be`, ce qui est **normal** étant donné que nous ne pouvons pas l’ajouter.

- ![Capture DNSSEC Analyzer](https://github.com/user-attachments/assets/45ccc1fc-f078-4b08-9e76-be30bada062d)

#####  [[DNSViz](https://dnsviz.net/)](https://dnsviz.net/)

- Représente graphiquement la chaîne de confiance DNSSEC.
- Affiche les enregistrements `DNSKEY`, `RRSIG`, `DS`, etc.
- Un avertissement est visible sur le lien entre `ephec-ti.be.` et `l1-4.ephec-ti.be.` en raison du `DS record` manquant dans la zone parente.
- ![image](https://github.com/user-attachments/assets/659df8d2-902e-4c45-b0f3-1e2df2067761)
![image](https://github.com/user-attachments/assets/82b981fc-a696-45df-b9e4-f4eb4289ee80)


####  2. Vérification avec `dig`

### ▶️ Récupération du record A et du RRSIG de `www.l1-4.ephec-ti.be`

```bash
dig +dnssec www.l1-4.ephec-ti.be @127.0.0.1
```

#### Interprétation :

- Si la réponse contient :
  - Un enregistrement `A`
  - Un enregistrement `RRSIG` associé
  - Et le **flag `ad`** dans l'en-tête de réponse
- ![image](https://github.com/user-attachments/assets/93f6a2bc-4490-4adc-9d29-d207a4f060e9)

Alors la signature DNSSEC est **valide localement** (même si la chaîne complète n’est pas disponible).

---

###  Récupération de la clé publique `DNSKEY`

```bash
dig +dnssec DNSKEY l1-4.ephec-ti.be @127.0.0.1
```

- Vérifiez que la réponse contient :
  - Un record `DNSKEY`
  - Un record `RRSIG` pour `DNSKEY`
- ![image](https://github.com/user-attachments/assets/8cf3a714-6824-4757-bd36-ecc86c300650)

Cela confirme que la **clé publique est bien signée**.

---

##  3. Vérification avec `delv`

`delv` (Domain Entity Lookup & Validation) est un outil permettant de tester la **validation DNSSEC complète**.

```bash
delv @127.0.0.1 www.l1-4.ephec-ti.be
```

#### Interprétation :

- Résultat `fully validated` = DNSSEC **fonctionnel (localement)**
- La sortie affiche le record `A` + `RRSIG`

## 2.4. Configurer un résolveur pour valider le DNSSEC


### Quelle(s) instruction(s) Bind permettent de contrôler si un résolveur effectue une validation DNSSEC ou non ?

**L'instruction clé est** : `dnssec-validation yes;` ou `dnssec-validation auto;`

Elle permet d’activer la vérification des signatures dans les réponses DNS, ce qui est **essentiel pour que DNSSEC apporte une réelle sécurité**. Un résolveur mal configuré ou non-validant rendrait la signature des zones inutile.

---

# Pour aller plus loin (facultatif)

Si vous avez réalisé des bonus, documentez-les ici.  

---

# Utilisation de l'IA:

Pour réaliser cette partie du TP, j’ai fait appel à l’IA ChatGPT comme un véritable assistant technique et un deuxième professeur. Elle m’a accompagné tout au long de la configuration de mon serveur DNS autoritaire, depuis les premières étapes de compréhension de Bind9 jusqu’à la création d’une image Docker personnalisée.

Au départ, je lui ai exposé mes objectifs : déployer Bind9 dans un conteneur Docker, désactiver la récursion pour que le serveur agisse uniquement comme un serveur autoritaire, puis vérifier le bon fonctionnement avec des requêtes `dig`. ChatGPT m’a alors guidé étape par étape, en m’aidant à rédiger les fichiers de configuration nécessaires (`named.conf`, fichier de zone) avec des explications détaillées sur chaque directive, ce qui m’a permis de bien comprendre ce que je faisais et pourquoi je le faisais.

Il m’a aussi aidé à structurer mes commandes Docker, à monter correctement mes fichiers dans le conteneur, et à diagnostiquer des erreurs courantes comme l’oubli de monter les bons volumes ou des erreurs de syntaxe dans les fichiers de zone. J’ai même pu tester mes configurations au fur et à mesure grâce à ses conseils sur les outils de validation (`named-checkconf`, `named-checkzone`), ce qui m’a évité bien des pertes de temps.

## Procédé

### Aide pour les TP et la documentation

Cela consistait en une demande du style : "peut tu m'aider à documenter et réaliser le travail suivant" suivi du point concerné par exemple :
 
![image](https://github.com/user-attachments/assets/a19e13e9-4ca6-477d-b520-9f92872cfd0c)

- cela me permet de lui mettre rapidement en contexte et de le mettre dans meme situation que moi, toujours en restant dans le meme chat avec lui pour qu'il y ait un suivi logique et cohérent et qu'il ait une vision global de ce qui s'est fait et ce qui est supposé à venir.

### Questions et explications 

- Je pouvais etre aussi amené à lui demandé d'expliquer des résultats :

- ![image](https://github.com/user-attachments/assets/eb0b2462-e89f-485b-b4e9-a13c99c3aadb)

- ![image](https://github.com/user-attachments/assets/409e6ded-b222-41ba-8a8b-847c997edd28)



L’utilisation de l’IA ne s’est donc pas limitée à une simple aide sans fond, elle m’a permis d’avancer avec plus de confiance, de comprendre ce que je mettais en place, et de gagner un temps considérable sur la recherche de solutions. Car oui la raison première de son utilisation est le manque de temps, et l'IA est d'une grande aide dans ces cas là.


