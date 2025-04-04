# TP4 : Mise en place et sécurisation du DNS public

# 1. Installation et configuration de Bind en tant que serveur autoritaire sur un VPS

Pour pouvoir disposer d'un DNS public, il faut avant tout disposer d'un **nom de domaine**.  Nous utiliserons comme domaine parent le domaine **ephec-ti.be**, et chacun de votre groupe disposera de son propre sous-domaine, nommé selon le pattern suivant : ```l[1|2]-[#groupe].ephec-ti.be```. Par exemple, le groupe 2TL1-1 disposera du nom de domaine ```l1-1.ephec-ti.be```.     
## 1.1. Préparation

### Mise en place de l'environnement de travail.  

**Organisation du VPS**

Quelle sera votre hiérarchie de répertoires?  

**Votre repository Github et son Wiki**

Quelle structure allez-vous donner au repository et au wiki ?  

**Méthode de configuration**

Quelle procédure de gestion des configurations votre groupe a-t'il choisi ? 
### Nom de domaine 

/l1-4.ephec-ti.be
# Mise en place du serveur DNS autoritaire avec Docker et Bind9

## 1.2.1 Premier test du conteneur

Dans cette section, nous allons mettre en place un serveur DNS autoritaire en utilisant Docker et l'image officielle de Bind9 fournie par l'Internet Systems Consortium (ISC).

### 1. Téléchargement et vérification de l'image Docker

Nous allons utiliser l'image officielle de Bind9 disponible sur Docker Hub. Avant de lancer le conteneur, il est recommandé de s'assurer que l'image est bien disponible sur le système.

Exécutez la commande suivante pour récupérer la dernière version stable de l'image :

```bash
sudo docker pull ubuntu/bind9
```

Une fois l'image téléchargée, vérifiez sa présence en listant les images Docker disponibles :

```bash
sudo docker images
```

Vous devriez voir une ligne contenant `ubuntu/bind9`.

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

Exécutez la commande suivante depuis votre VPS :

```bash
dig @localhost www.google.com
````

si dig n'est pas installé sur la machine, vous pouvez effectuer la commande suivante :

```bash 
sudo apt update && sudo apt install -y dnsutils
```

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
Cela dépend :
- **Oui**, si vous souhaitez fournir des résolutions de type PTR (nom depuis une IP) pour les adresses IP de votre sous-domaine.
- **Non**, si le serveur ne gère que des enregistrements directs et qu’aucun service ne requiert cette résolution.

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

- Indiquez le screenshot avec l'état de validation Zonemaster
- Expliquez avec vos mots ce que signifie chaque test
- Faites le bilan de cette validation sur votre zone : quels sont les points d'amélioration ?  Si vous pouvez les réalisez, documentez les changements réalisés et montrez bien les screenshots du test de validation Zonemaster avant et après les modifications. 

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
l1-4.ephec-ti.be. IN DS 60841 5 2 BF28C6A022E434AB705939E884736B1957AF0337E728D93DA1C3ABC8A4A4AE7F
```

> 📌 **Note** : Le `60841` est l’identifiant de clé (Key ID), `5` est l’algorithme, et `2` est le type de hash (SHA-256).


## 2.3. Tester la sécurisation d'une zone DNS

<html>
<body>
<!--StartFragment--><html><head></head><body><p>Parfait ! Maintenant qu’on a sécurisé ta zone avec DNSSEC et généré le <code inline="">DS record</code>, on peut <strong>tester et documenter</strong> cette sécurisation.</p>
 
<h3> 1. Vérification via des outils en ligne</h3>
<h4> <a href="https://dnssec-analyzer.verisignlabs.com/">DNSSEC Analyzer (Verisign Labs)</a></h4>
<ul><li>
<p>Permet d’analyser l’ensemble de la chaîne de confiance DNSSEC et d'afficher les éventuelles erreurs de configuration.</p>
<p>Dans notre cas, l’analyse renvoie tout en <strong>vert</strong> sauf le <strong>DS record manquant</strong> dans la zone parente <code inline="">ephec-ti.be</code>, ce qui est <strong>normal</strong> étant donné que nous ne pouvons pas l’ajouter.</p>
</li></ul>

<h4>🔗 <a href="https://dnsviz.net/">DNSViz</a></h4>
<ul><li>
<p>Représente graphiquement la chaîne de confiance DNSSEC.</p>
<p>Affiche les enregistrements <code inline="">DNSKEY</code>, <code inline="">RRSIG</code>, <code inline="">DS</code>, etc.</p>
<p>Un avertissement sera présent sur le lien entre <code inline="">ephec-ti.be.</code> et <code inline="">l1-4.ephec-ti.be.</code> en raison du <code inline="">DS record</code> absent dans la zone parente.</p>
</li></ul>
<hr>
<h3>🧰 2. Vérification avec <code inline="">dig</code></h3>
<h4>🔎 Récupération du record A et du RRSIG de <code inline="">www.l1-4.ephec-ti.be</code></h4>
<pre><code class="language-bash">dig +dnssec www.l1-4.ephec-ti.be @127.0.0.1
</code></pre>
<h4>✅ Interprétation :</h4>
<ul><li>
<p>Si la réponse contient :</p>
<ul><li>
<p>Un enregistrement <code inline="">A</code></p>
<p>Un enregistrement <code inline="">RRSIG</code> associé</p>
<p>Et le <strong>flag <code inline="">ad</code></strong> dans l'en-tête de réponse</p>
</li></ul>
</li></ul>
<p>Alors la signature DNSSEC est <strong>valide localement</strong> (même si la chaîne n’est pas complète).</p>
<hr>
<h4>🔐 Récupération de la clé publique DNSKEY</h4>
<pre><code class="language-bash">dig +dnssec DNSKEY l1-4.ephec-ti.be @127.0.0.1
</code></pre>
<ul>
<li>
<p>On vérifie qu’on obtient bien :</p>
<ul>
<li>
<p>Un record <code inline="">DNSKEY</code></p>
</li>
<li>
<p>Un record <code inline="">RRSIG</code> pour <code inline="">DNSKEY</code></p>
</li>
</ul>
</li>
</ul>
<p>Cela indique que la clé publique est bien signée.</p>
<hr>
<h4>🧱 Vérification de la chaîne de confiance (optionnelle)</h4>
<pre><code class="language-bash">dig +dnssec DS l1-4.ephec-ti.be @127.0.0.1
</code></pre>
<ul>
<li>
<p>Dans un environnement réel, cela permettrait de vérifier que le <strong>DS</strong> est bien publié dans la zone parente.</p>
</li>
<li>
<p>⚠️ Dans notre cas, cette requête ne retourne <strong>aucun résultat</strong> car nous ne pouvons pas modifier la zone <code inline="">ephec-ti.be</code>.</p>
</li>
</ul>
<hr>
<h3>🧪 3. Vérification avec <code inline="">delv</code></h3>
<p><code inline="">delv</code> (Domain Entity Lookup &amp; Validation) est un outil pour tester la <strong>validation DNSSEC complète</strong> :</p>
<pre><code class="language-bash">delv @127.0.0.1 www.l1-4.ephec-ti.be
</code></pre>
<h4>✅ Interprétation :</h4>
<ul>
<li>
<p>Résultat <code inline="">fully validated</code> = DNSSEC fonctionnel (localement)</p>
</li>
<li>
<p>La sortie affiche le record A + RRSIG</p>
</li>
</ul>

</body></html><!--EndFragment-->
</body>
</html>

## 2.4. Configurer un résolveur pour valider le DNSSEC

- Quelle(s) instruction(s) Bind permettent de contrôler si un résolveur effectue une validation DNSSEC ou non?  

# Pour aller plus loin (facultatif)

Si vous avez réalisé des bonus, documentez-les ici.  