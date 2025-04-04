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

/ 
# Mise en place du serveur DNS autoritaire avec Docker et Bind9

## 1.2.1 Premier test du conteneur

Dans cette section, nous allons mettre en place un serveur DNS autoritaire en utilisant Docker et l'image officielle de Bind9 fournie par l'Internet Systems Consortium (ISC).

### 1. Téléchargement et vérification de l'image Docker

Nous allons utiliser l'image officielle de Bind9 disponible sur Docker Hub. Avant de lancer le conteneur, il est recommandé de s'assurer que l'image est bien disponible sur le système.

Exécutez la commande suivante pour récupérer la dernière version stable de l'image :

```bash
sudo docker pull internetsystemsconsortium/bind9:9.18
```

Une fois l'image téléchargée, vérifiez sa présence en listant les images Docker disponibles :

```bash
sudo docker images
```

Vous devriez voir une ligne contenant `internetsystemsconsortium/bind9` avec la version `9.18`.

- ![image](https://github.com/user-attachments/assets/2e1013eb-340c-4f59-9eee-b34868a22c67)

---

### 2. Lancement du conteneur Bind9

Nous allons maintenant démarrer un conteneur basé sur cette image, en mappant les ports DNS du conteneur sur ceux du VPS.

```bash
sudo docker run \
        -d \
        --name=dns \
        -p 53:53/udp \
        -p 53:53/tcp \
        internetsystemsconsortium/bind9:9.18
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
- ![image](https://github.com/user-attachments/assets/5a524c66-ce6c-4d5e-8ee1-8af9bc549bd3)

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

Observez la réponse retournée par Bind9. Plusieurs scénarios sont possibles :

![image](https://github.com/user-attachments/assets/c351a848-03e2-4c9d-9b82-6cb46d6d0454)


1. **Réponse valide avec une adresse IP** : Cela signifie que le serveur Bind agit en tant que résolveur récursif et est capable d'obtenir l'adresse IP de `www.google.com`.
2. **SERVFAIL ou NXDOMAIN** : Cela signifie que le serveur n'est pas configuré pour effectuer de la résolution récursive ou qu'il est en mode cache uniquement.
3. **Absence de réponse ou erreur de connexion** : Cela peut être dû à un problème de configuration ou au fait que le conteneur Bind9 ne fonctionne pas correctement.

---

### 4. Conclusions

Si le serveur retourne une réponse avec une adresse IP, cela signifie qu'il fonctionne en mode récursif par défaut. Cependant, comme notre objectif est de configurer un serveur **autoritaire**, nous devrons adapter la configuration pour qu'il ne réponde qu'aux requêtes concernant les zones qu'il gère.

Si le serveur ne répond pas correctement, nous devrons examiner les logs pour identifier le problème :

```bash
sudo docker logs dns
```

L'étape suivante consistera à configurer Bind9 pour le rendre **autoritaire** et définir une zone spécifique.

/ 

### 1.2.2. Configuration du mode autoritaire 

- Pour chacune des trois fonctionnalités listées plus haut, quelle(s) instruction(s) permet sa mise en oeuvre? 
- Pourquoi interdit-on la récursion ? 
- Devez-vous configurer une zone inverse pour votre sous-domaine ?  Pourquoi ?  


Reproduisez ici votre fichier ```named.conf``` ainsi que votre fichier de zone.  Indiquez également pour chacun le lien vers la version courante sur le repository.  

Faites le bilan de la validation : 
- Quelles commandes avez-vous utilisées? 
- Quels résultats avez-vous obtenus, et quelles conclusions pouvez-vous en tirer sur le fonctionnement de votre serveur DNS ?  
- Comment avez-vous configuré les logs ? Y avez-vous bien accès ? 
## 1.2.3. Construction d'une image pour votre serveur autoritaire

- Documentez votre Dockerfile. 
- Comment avez-vous validé votre image ? 
## 1.3. Délégation de la zone

- Indiquez ici les deux Resource Records à transférer à la zone parente
- Montrez via des screenshots que la délégation fonctionne.  

## 1.4. Validation du serveur autoritaire

- Indiquez le screenshot avec l'état de validation Zonemaster
- Expliquez avec vos mots ce que signifie chaque test
- Faites le bilan de cette validation sur votre zone : quels sont les points d'amélioration ?  Si vous pouvez les réalisez, documentez les changements réalisés et montrez bien les screenshots du test de validation Zonemaster avant et après les modifications. 

## 1.5. Pour aller plus loin [facultatif]

Si vous avez mis en place un des bonus proposés, documentez votre travail ici. 
# 2.  Sécurisation DNSSEC

## 2.1. Génération des clés et signature de la zone

- Documentez les modifications effectuées
- Après redémarrage de votre serveur, quels changements observez-vous? 
## 2.2. Validation de la clé publique via la zone parente

- Documentez la procédure de création du record DS
- Reproduisez ici votre record DS. 

## 2.3. Tester la sécurisation d'une zone DNS

 - Documentez et commentez ici les résultats obtenus en validant votre configuration avec les trois outils mentionnés. 
## 2.4. Configurer un résolveur pour valider le DNSSEC

- Quelle(s) instruction(s) Bind permettent de contrôler si un résolveur effectue une validation DNSSEC ou non?  

# Pour aller plus loin (facultatif)

Si vous avez réalisé des bonus, documentez-les ici.  




