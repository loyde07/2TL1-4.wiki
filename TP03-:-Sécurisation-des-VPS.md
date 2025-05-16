
## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH

Dans la TODO list ci-dessous, merci d'indiquer ce qui est réalisé et de documenter les commandes que vous avez utilisées (NOTE : Attention à ne pas mettre d'informations sensibles tel que des mots de passe si votre Wiki est accessible publiquement!.  

Indiquez également soigneusement, pour chaque point, comment vous avez **validé** son implémentation. 

- [x] Mettre à jour le système d'exploitation
```
sudo apt update
sudo apt upgrade
```


- [x] Modifier le port d'écoute SSH par défaut. 
Le port d'écoute SSH a été modifié dans le fichier /etc/ssh/sshd_config comme suit :
```
port 2222
```
- [x] Créer un utilisateur avec des droits restreints

```
sudo adduser user
sudo usermod -aG sudo user
sudo usermod -aG docker user
```


- [x] Désactiver l'accès SSH de l'utilisateur ```root```
Éditer le fichier /etc/ssh/sshd_config et ajouter :

```
PermitRootLogin no
```
- [x] Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)
```
sudo apt install ufw
sudo ufw allow 2222/tcp 53/tcp 53/udp
sudo ufw enable
```
- [x] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)

On peut installer Fail2Ban avec la commande sudo apt install fail2ban. Les règles par défaut se trouvent dans le fichier /etc/fail2ban/jail.conf
```
[DEFAULT]
bantime = 10m
findtime = 10m
maxretry = 5
backend = systemd

[sshd]
enabled = true
port = 2222
logpath = /var/log/auth.log
```


## 2. Mise en place de l'authentification SSH par clé
* Vérification de la clé existante sur la machine locale :
```
ls ~/.ssh/
```
➜La clé id_rsa et sa version publique id_rsa.pub existaient déjà.

* Copie de la clé publique sur le VPS :
```
ssh-copy-id -i ~/.ssh/id_rsa.pub -p 2222 rajae@54.**.**.**

```
➜ Cela a ajouté automatiquement la clé dans le fichier ~/.ssh/authorized_keys du VPS.

* Connexion au VPS avec la clé privée (sans mot de passe) :
```
ssh -i ~/.ssh/id_rsa -p 2222 rajae@54.**.**.**
```
* Désactivation de l’authentification par mot de passe sur le VPS :
```
sudo nano /etc/ssh/sshd_config
```
➜ Ajouter cette ligne : PasswordAuthentication no
* Redémarrage du service SSH :
```
sudo systemctl restart ssh
```








.  
## 3.  Prise en main du VPS
Pour afficher un site web statique, il suffit de lancer un conteneur Nginx avec la commande suivante :
```
sudo docker run -d -p 80:80 nginx
```
![image](https://github.com/user-attachments/assets/bd220135-e62b-47af-b50e-04ed08a8f5bb)


