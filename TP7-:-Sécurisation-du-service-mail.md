
# Introduction

# Environnement de travail et organisation

Jusqu'à présent, trois services ont été mis en place sur les VPS, chacun étant organisé dans un répertoire spécifique afin d'assurer une gestion claire et structurée. L'environnement de travail repose sur une organisation par répertoire dans `/home/user/services`, où chaque service est isolé, ce qui permet une gestion facile et indépendante. Les services en place et les futurs services seront placés dans les répertoires suivants :

- `/home/user/services/bind9` : Ce répertoire héberge le service DNS, qui est géré avec Bind9. Il est configuré pour assurer la résolution des noms de domaine pour les différents sous-domaines du projet.
- `/home/user/services/nginx` : Ce répertoire contient la configuration du serveur web Nginx, qui gère l’hébergement des sites et des services web. Il est configuré pour rediriger et servir le contenu via HTTPS grâce à l'intégration de certificats SSL.
- `/home/user/services/mailserver` : Ce répertoire est dédié à l’hébergement du service mail, qui utilise l'image Docker `docker-mailserver`. Ce service est configuré pour gérer l'envoi et la réception de courriels, avec un focus particulier sur la sécurité des communications.

# 1.  Mise en place du service mail

- Documentez brièvement les étapes principales de la configuration, afin de pouvoir la reproduire en cas de problème.  
- Indiquez les tests effectués pour vérifier le bon fonctionnement du service mail, sous forme d'une procédure de validation. 
- Montrez le résultat de cette première évaluation du service mail avec MXToolbox. 

### Réponses aux questions

1. Comment sont gérés les utilisateurs?  Via les utilisateurs Unix, un fichier, une DB? 
2. Quel est le format de mailbox utilisé?  

#  **1. Mise en place du service mail**

---
## 1.1. Configuration au niveau du DNS 

####  Résultat final de la zone `l1-4.ephec-ti.be.` après modifications

```dns
$ORIGIN l1-4.ephec-ti.be.
$TTL 86400
@   IN  SOA   ns.l1-4.ephec-ti.be.    admin.l1-4.ephec-ti.be. (
            2025040602
            21600
            3600
            1209600
            86400 )

      IN    NS     ns.l1-4.ephec-ti.be.
ns    IN    A      54.36.182.207
www   IN    A      54.36.182.207
blog  IN    CNAME  www.l1-4.ephec-ti.be.

; --- POUR LE SERVICE MAIL ---
@     IN    MX     10 mail.l1-4.ephec-ti.be.
mail  IN    A      54.36.182.207
```

On a ajouter les deux Resource Records suivants :

- 1. Enregistrement MX  

Ce RR dit que le serveur mail officiel est `mail.l1-4.ephec-ti.be.` :

```dns
@     IN     MX     10 mail.l1-4.ephec-ti.be.
```

- 2. Enregistrement A pour le serveur mail 
 
On déclarer le nom `mail.l1-4.ephec-ti.be.` et on le fait pointer vers l'IP de notre VPS :

```dns
mail  IN     A      54.36.182.207
```

- 3. configuration du **PTR**

Ici on va faire pointer le reverse DNS vers notre FQDN. Il faut alors contacter notre fournisseur vps qui gère le domaine parent (M. Van den Schrieck) et lui envoyer les informations suivantes :

```
- Nom demandé : mail.l1-4.ephec-ti.be.
- IP concernée : 54.36.182.207
- PTR actuel : vps-75f0021f.vps.ovh.net.
```

---

##  **1.2 Récupération et configuration des fichiers**

### 1. Initialisation :

- On va commencer par créer le répertoire dans lequel va se trouver le service mail et ses fichier de configuration. Depuis le répertoire contenant les autres services (`/home/user/services`) on effectue la commande suivante:
 
```bash
mkdir mailserver && cd mailserver
```

### 2. Récupèrer les fichiers de configuration :

- On effectue la commande suivante pour récupérer les fichier de configuration du service mail.
 
```bash
DMS_GITHUB_URL="https://raw.githubusercontent.com/docker-mailserver/docker-mailserver/master"
wget "${DMS_GITHUB_URL}/compose.yaml"
wget "${DMS_GITHUB_URL}/mailserver.env"
```
à present On  que les fichiers **compose.yaml** et **mailserver.env** sont apparu dans le répertoire `mailserver`
![image](https://github.com/user-attachments/assets/6e365fc5-90f6-457f-8307-a9aa5a756cab)

### 3 : Configuration des fichiers 

#### 3.1 `compose.yaml`
- Après modfication, le fichier `compose.yaml` sera le suivant :  

```yaml
services:
  mailserver:
    image: ghcr.io/docker-mailserver/docker-mailserver:latest
    container_name: mailserver
    # Provide the FQDN of your mail server here (Your DNS MX record should point to this value)
    hostname: mail.l1-4.ephec.be
    env_file: mailserver.env
    # More information about the mail-server ports:
    # https://docker-mailserver.github.io/docker-mailserver/latest/config/security/understanding-the-ports/
    ports:
      - "25:25"    # SMTP  (explicit TLS => STARTTLS, Authentication is DISABLED => use port 465/587 instead)
      - "143:143"  # IMAP4 (explicit TLS => STARTTLS)
      - "465:465"  # ESMTP (implicit TLS)
      - "587:587"  # ESMTP (explicit TLS => STARTTLS)
      - "993:993"  # IMAP4 (implicit TLS)
    volumes:
      - ./docker-data/dms/mail-data/:/var/mail/
      - ./docker-data/dms/mail-state/:/var/mail-state/
      - ./docker-data/dms/mail-logs/:/var/log/mail/
      - ./docker-data/dms/config/:/tmp/docker-mailserver/
      - /etc/localtime:/etc/localtime:ro
    restart: always
    stop_grace_period: 1m
    # Uncomment if using `ENABLE_FAIL2BAN=1`:
    # cap_add:
    #   - NET_ADMIN
    healthcheck:
      test: "ss --listening --tcp | grep -P 'LISTEN.+:smtp' || exit 1"
      timeout: 3s
      retries: 0
```
Le fichier `compose.yaml` du service mail définit la configuration d'un serveur de messagerie Docker via l'image `ghcr.io/docker-mailserver/docker-mailserver`. Voici ses éléments spécifiques :

- **hostname** : Définit le nom complet du serveur de messagerie (`mail.l1-4.ephec.be`), à utiliser dans les enregistrements DNS MX.
- **env_file** : Charge les variables d'environnement depuis un fichier externe (`mailserver.env`), permettant de configurer le serveur de messagerie de manière sécurisée.
- **ports** : Mappe plusieurs ports pour les protocoles de messagerie comme SMTP, IMAP et ESMTP, avec différentes configurations de sécurité (STARTTLS et TLS implicite).
- **volumes** : Monte des volumes pour persister les données de mails, l'état, les logs et la configuration, garantissant la pérennité des informations même après un redémarrage du conteneur.
- **stop_grace_period** : Permet un délai de 1 minute avant l'arrêt du conteneur pour une fermeture propre.
- **healthcheck** : Vérifie que le service SMTP est bien en écoute via la commande `ss`, assurant ainsi que le service de messagerie est fonctionnel.

#### 3.2 `mailserver.env`

`mailserver.env` contient des variables d'environnement essentielles pour le service mail. En particulier, l'édition de la variable `SSL_TYPE` permet de spécifier le type de certificat SSL que le serveur mail doit utiliser pour sécuriser les communications. En définissant cette variable à la valeur `letsencrypt`, on indique que le serveur doit utiliser un certificat SSL généré par Let's Encrypt, une autorité de certification gratuite et automatisée. 

Cela permet d'assurer une communication sécurisée (chiffrement TLS) pour les échanges de courriers électroniques sur le serveur mail.

Pour ce faire, on ouvre le fichier et on modifie la ligne `SSL_TYPE` pour lui donner la valeur letsencrypt

```env
SSL_TYPE=letsencrypt
```

---

## **4 Certificats TLS**

Comme pour le TP précèdent, il va falloir définir un certificat pour le domaine `mail.l1-4.ephec-ti.be`, à ce stade le domaine devra etre ajouté dans le zone parent.

```bash
sudo certbot certonly --standalone -d mail.l1-4.ephec-ti.be
```

Maintenant on peut voir le certificats dans :
```
/etc/letsencrypt/live/
```
![image](https://github.com/user-attachments/assets/5eab251a-4ce4-41ab-a3c9-ea7437d47628)


## 5 : Lancer le serveur**

- On lance le conteneur avec la commande :
```bash
docker compose up -d
```

- Vérifie que tout fonctionne :
```bash
docker logs -f mailserver
```

---

## **6 : Création des utilisateurs**
la commande `docker exec -ti \<CONTAINER NAME\> setup email add user@example.com` nous permet de créer des utilisateur mail on va alors créer les deux utilisateurs suivants pur effectuer nos futur tests. 
Premier utilisateur mail :
```bash
docker exec -ti mailserver setup email add adam@l1-4.ephec-ti.be
```
mot de passe : **123**

Le deuxieme deuxième utilisateur pour tester :
```bash
docker exec -ti mailserver setup email add ayoub@l1-4.ephec-ti.be
```
mot de passe : **321**

Pour postmaster, on va lui associer  l'alias au premier utilisateur crée :

```bash
docker exec -ti mailserver setup alias add postmaster@l1-4.ephec-ti.be adam@l1-4.ephec-ti.be
```

---

### Tests de fonctionnement**

#### Configuration d’un client mail:

On va se rendre sur `Thunderbird` et entrer les données utilisateur afin de se connecter à l'un deux et tenter d'envoyer des mails entres **users**  

![image](https://github.com/user-attachments/assets/3874bc05-1c72-4aea-8a80-51ec26cc48a8)


- Serveur IMAP : `mail.l1-4.ephec-ti.be`, port 993, SSL/TLS
- Serveur SMTP : `mail.l1-4.ephec-ti.be`, port 465, SSL/TLS
- Identifiants : les adresses créées et le mot de passe défini

#### Tests :

-1. Echange de message entre users du domaine : 

  Ici  Adam et Ayoubs'echange des messages depuis le domaine en utilisant l'interface de thunderbird

  ![image](https://github.com/user-attachments/assets/4151fef4-6bb6-4a62-80c5-cdc46b5b1237)

-2. Echange entre un mail interne et un email externe (ici alh.diallo@students.ephec.be), du domaine vers l'extérieur : 
  
  ![image](https://github.com/user-attachments/assets/6b68c9b0-93d1-45c7-97f2-b30e9ce81520)

  - Il est intéressant de noter que le mail à été placé dans les indésirable , cela est du à plusieurs raison notamment la non implémentation des protections anti-spam comme SPF, DKIM et DMARC reeconnu par les fournisseurs. Ce qui aura pour conséquence de définir ce mail comme étant un spam .

-3.  Echange entre un mail externe et un mail interne, de l'extérieur vers le domaine : 

  ![image](https://github.com/user-attachments/assets/9d572ea5-0145-46a9-8c1b-c2816ac2f38a)

---

## **8 : Évaluation avec MXToolbox**

![image](https://github.com/user-attachments/assets/036becba-f7f1-4f78-b3a4-f6d18e140577)
  - Dans l'ensemble tout est bon jusque là à savoir que le serveur sa bien été configurer pour le reverse DNS, le hostname à été validé , SMTP et TLS sont bon et le serveur n'est pas en open relay.

  - Le seul point à noté c'est à la fin indiquant que l'accès à été refusé pour l'envoie de message depuis le domaine vers l'extérieur étant donné que le serveur n'est pas encore configurer pour les convention anti-spam reconnus (ce que j'ai cité plus tôt).

```
RCPT TO:<test@mxtoolboxsmtpdiag.com>
554 5.7.1 <test@mxtoolboxsmtpdiag.com>: Relay access denied [204 ms]
```

---

## **Réponses aux questions**

###  Comment sont gérés les utilisateurs ?
Ils sont **gérés par un fichier dans le conteneur**, via le script `postfix-accounts.cf`. Ce ne sont pas des utilisateurs Unix , ni une base de données. Il est situé depuis le répertoire du serveur mail à cette adresse `mailserver/docker-data/dms/config`. On voit qu'il contient l'adresse mail des utilisateurs ainsi que leur mot de passe crypter en **SHA512**. 

###  Quel est le format de mailbox ?

Le format utilisé est **Maildir**, stocké depuis le repertoir contenant les services dans :
`
/mailserver/docker-data/dms/mail-data/l1-4.ephec-ti.be
`
Chaque utilisateur a un dossier avec `new`, `cur`, `tmp`, etc., conformément au standard **Maildir**.

![image](https://github.com/user-attachments/assets/3186d12a-d7d6-4931-b42d-435c7bed25b0)


---

# 2. Sécurisation du service mail


## 2.1. Analyse du chiffrement TLS

### Réponses aux questions

- Indiquez et analyser les ports ouverts pour le chiffrement du mail

Pour vérifier les ports utilisé par le serveur mail on peut taper la commande `docker ps` ce qui nous donne ce résultat : 
![Capture d'écran 2025-04-16 111323](https://github.com/user-attachments/assets/3de43581-6e03-46d6-9a19-a2e4815ffd31)

On voit donc que le serveur mail utilise plusieurs ports tcp différents : 
* Le port 25/tcp 
* Le port 143/tcp
* Le port 465/tcp
* Le port 587/tcp
* Le port 110/tcp
* Le port 995/tcp
* Le port 993/tcp
=> Ces ports correspondent justement à différents services utilisés par un serveur mail pour la gestion de sécurité ou pour l'accès aux services mails. 


On peut constater le même résultat en tapant la commande `netstat -nltpu` : 
![Capture d'écran 2025-04-16 112020](https://github.com/user-attachments/assets/e167ef6b-af54-49be-839b-4b5cc705f145)
![Capture d'écran 2025-04-16 112045](https://github.com/user-attachments/assets/1f155548-c869-477f-9447-2b6b75ee88c7)

- Analysez votre capture Wireshark. 
Démarrez une capture Wireshark sur votre poste client avant d'envoyer un message depuis un compte de votre domaine, puis de le recevoir.  


	- Pour l'envoi, quel est le numéro de port utilisé?  S'agit-il de TLS implicite ou explicite (voir STARTTLS) ?
	- Même question pour la réception.  

**Pour l'envoie du mail : **
![Capture d'écran 2025-04-16 121445](https://github.com/user-attachments/assets/d8721c48-f7eb-476f-87e7-8f2dde491571)

Le numéro de port utilisé est le `465` et il s'agit donc d'un port pour TLS implicite. On observe dans la capture wireshark que Thunderbird démarre la connexion avec un paquet TLS dès le début : `TLSv1.2 Client Hello` ce qui montre  que le c'est implicite (SMTPS). De plus, il n’y a pas de STARTTLS, car le chiffrement commence directement après la connexion TCP.

**Pour la réception du mail : **
![Capture d'écran 2025-04-16 123850](https://github.com/user-attachments/assets/fe114dfb-77f2-4605-aa2b-96656e1ec94e)

![Capture d'écran 2025-04-16 123915](https://github.com/user-attachments/assets/bf0d2a11-73cf-44d0-8877-e7ff89fc1319)

Le Le numéro de port utilisé est le `993` et il s’agit donc d’un port TLS implicite.
Aucune commande STARTTLS n’est utilisée, puisque le chiffrement est actif dès le début (on le voit car commence direct part TLSv1.2)

### Bonus
Documentez les éventuels bonus mis en place.  

## 2.2.  Authentification du domaine 

### 2.2.1. L'alignement des records MX-PTR-A 

*MX:
On a ensuite vérifié que le domaine principal l1-4.ephec-ti.be possède un enregistrement MX.

![image](https://github.com/user-attachments/assets/f87598c1-f127-48f4-8a6e-cf46bc04b453)

il existe bien un record MX qui pointe vers mail.l1-4.ephec-ti.be


* PTR:

Ensuite, on a fait un test PTR (Reverse Lookup).on a vérifié que l’adresse IP publique de notre VPS (54.36.182.207) renvoie bien vers le nom mail.l1-4.ephec-ti.be.

![image](https://github.com/user-attachments/assets/c5a7a428-f143-4632-8a28-033d86327b12)
*record A:

on a vérifié l’enregistrement A du domaine mail.l1-4.ephec-ti.be.
Le domaine mail.l1-4.ephec-ti.be pointe correctement vers l’adresse IP 54.36.182.207.

![image](https://github.com/user-attachments/assets/8d29afee-a12d-49e2-9e7e-3ec0bbf497b8)

Les trois enregistrements MX, A et PTR sont bien alignés. C
### 2.2.2. SPF

Dans notre fichier de zone DNS, on a ajouté la ligne suivante :

```
@   IN  TXT  "v=spf1 mx -all"
```

- On a redémarré le service DNS après modification pour appliquer les changements.
- Pour vérifier si le SPF est bien publié, on a utilisé MXToolbox > SPF Record Lookup et entré notre domaine l1-4.ephec-ti.be.

![image](https://github.com/user-attachments/assets/65630a6e-1d03-4934-9225-75a6fc0aa10f)

on a envoyé un mail depuis notre domaine (adam@l1-4.ephec-ti.be) vers une adresse externe alh.diallo@students.ephec.be.

### Résultat :

* Le mail a bien été reçu

* Il est toutefois arrivé dans le dossier spam

* ![image](https://github.com/user-attachments/assets/72a7d07a-665a-47bd-bd74-8a16adfd3ed1)



### 2.2.3. DKIM

* On génère la paire de clés avec cette commande :

![image](https://github.com/user-attachments/assets/12cd55f5-e09a-4a9d-ba40-175230e30125)

* Une fois la commande exécutée, les clés sont générées et disponibles dans le dossier :

![image](https://github.com/user-attachments/assets/df716fec-7fc1-405f-b094-c51704a6c21f)

### Ajout du record DKIM dans le DNS:

![image](https://github.com/user-attachments/assets/58343224-14fd-4813-9dcc-d4546001a415)

- Validation de la signature DKIM dans un en-tête de mail 

![image](https://github.com/user-attachments/assets/8f226e81-0d0e-4f67-a4ab-cbffdcddd902)


* dkim=pass: La signature DKIM a été trouvée dans l’en-tête du mail et correctement vérifiée .
* header.d=l1-4.ephec-ti.be: Le domaine signé par DKIM est bien l1-4.ephec-ti.be. 
* spf=pass: L’adresse IP du serveur (54.36.182.207) est autorisée à envoyer des mails pour ce domaine.

Récupération de l’adresse de test : 
Le site https://dkimvalidator.com/ m’a donné l’adresse de test suivante :

```
Thhf856tnyjBkw@dkimvalidator.com
```

Nous avons envoyé un email à l’adresse Thhf856tnyjBkw@dkimvalidator.com depuis l’adresse ayoub@l1-4.ephec-ti.be :

![image](https://github.com/user-attachments/assets/aa4686fd-c364-4fb9-9855-a7467e2c0878)

- L’en-tête DKIM présent dans l’analyse contient les éléments suivants :

* DKIM-Signature Présente :  prouve que le message est signé.
* d= l1-4.ephec-ti.be,le domaine qui a signé le message.




### 2.2.4. DMARC


- Documentez brièvement la mise en place du DMARC et commentez le résultat MXToolbox obtenu. 
 on a utilisé un générateur de record DMARC . On a ensuite ajouté ce record dans le fichier de zone DNS du domaine l1-4.ephec-ti.be.

```
_dmarc.l1-4.ephec-ti.be. IN TXT "v=DMARC1; p=none; rua=mailto:admin@l1-4.ephec-ti.be"
```
 
le résultat MXToolbox obtenu:

![image](https://github.com/user-attachments/assets/166bc8cb-ed6e-459e-b71f-20b6869e42d5)

* DMARC Record Published : mon enregistrement DMARC est bien détecté.

* DMARC Syntax Check : la syntaxe est correcte.

* DMARC External Validation : les serveurs externes peuvent lire mon enregistrement pour envoyer des rapports.

* DMARC Multiple Records : aucun conflit, un seul enregistrement est pris en compte.


- Montrez le score SpamAssassin et commentez-le.  Comment l'optimiser?  

```
c9mjm93aj3nbtb@dkimvalidator.com
```
![image](https://github.com/user-attachments/assets/57153d36-30bd-4d24-ab1e-cf96a7648cc3)

SpamAssassin Score: 0.446 donc le message n’a PAS été considéré comme spam.




## 2.3. Filtrage du spam

- Documentez brièvement l'activation et la configuration de SpamAssassin.  

On va dans le dossier **mailserver.env** via à la commande `nano mailserver.env` et nous allons modifier la variable **ENABLE_SPAMASSASSIN** que l'on va définir comme suivant afin de pouvoir l'activer : `ENABLE_SPAMASSASSIN=1`

![Capture d'écran 2025-04-14 162055](https://github.com/user-attachments/assets/7953542d-9d07-4f6a-9522-f6c7a85ebd87)

Ensuite on redémarre le serveur via la commande `docker-compose restart` pour que les changements puissent prendre effet : 

![Capture d'écran 2025-04-14 162455](https://github.com/user-attachments/assets/1a7c7947-d2ed-40b8-ba93-263432572272)

- Validez son fonctionnement via la réception d'un email valide

**Email valide :**

![Capture d'écran 2025-04-18 222032](https://github.com/user-attachments/assets/374aaff9-3d2d-4ce7-bf5e-9668d837dceb)

Analyse du mail : 

![Capture d'écran 2025-04-18 222046](https://github.com/user-attachments/assets/8f36d9be-d4fa-4984-879f-b6f2446adc00)


=> On peut voir dans l'analyse de ce mail (contrairement à celui ci-dessous), qu'il n'y a pas d'en-tête `x-spam ...` qui s'affiche et cela est tout à fait normal. En effet, l'email envoyé, est un email valide or le SpamAssassin ajoute que des en-têtes si il considère que le mail est suspect, que c'est un spam. De plus, le SpamAssassin rajoute des en-têtes que si le score dépasse `SA TAG` ici configuré à 2.0 (on le voit dans le fichier mailserver.env)

![Capture d'écran 2025-04-18 223026](https://github.com/user-attachments/assets/a95dc4b9-9b23-40bf-8cad-d8879d1f8d87)


- Validez son fonctionnement via la réception d'un email suspect

**Email Suspect:**

![Capture d'écran 2025-04-18 221856](https://github.com/user-attachments/assets/434d8c45-a159-480d-94b8-ccb4b813614e)

Analyse du mail: 

![Capture d'écran 2025-04-18 221927](https://github.com/user-attachments/assets/4944a673-d2f4-4197-abee-25c5e72dcb27)

![Capture d'écran 2025-04-18 221947](https://github.com/user-attachments/assets/8cd48779-807a-431e-af00-f19fd5b4e63b)

=> Suite à l'envoie d'un mail suspect, lors de l'analyse de celui-ci, le SpamAssassin affiche les en-têtes.

**Plus en détail:**

* X-Spam-Flag : YES -> ça veut dire que le message a été considéré comme spam selon le seuil défini (SA_KILL) donc ici en occurrence l'email > 2.0 (seuil défini pour "SA_KILL")

* X-Spam-Score: 1000.2 ->  c’est le score total de spam attribué au message par SpamAssassin : plus il est élevé, plus le message est suspect (ici, c’est énorme à cause du GTUBE).

* X-Spam-Level: ***********... -> les étoiles * représentent à quel point le message est un spam (disons le score attribué pour le spam qu'est le message) 

* X-Spam-Status: Yes, score=1000.2 tagged above=2 required=6.31

 ->  Cela indique que :

* le message est spam (Yes),

* il a eu un score de 1000.2,

* il a été tagué car son score dépasse le seuil de SA_TAG=2,

et il a été considéré comme spam car le score dépasse SA_TAG2=6.31.

# 3. Serveur mail secondaire (bonus)
Si vous avez mis en place un serveur mail secondaire, documentez la configuration choisie.  