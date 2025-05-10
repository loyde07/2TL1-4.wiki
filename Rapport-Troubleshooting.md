
# 1. Bug report
voire lien vers l'issue pour la première partie : [ici](https://github.com/loyde07/2TL1-4/issues/1) 
# 2. Analyse du problème

## Premier Symptome
- Commande : depuis le worker, `ping ip_vps_principal` à savoir `ping 54.36.182.207`

- Résultat obtenu : aucun problème 
- Conclusions : la connection entre les vps est bonne, 

![image](https://github.com/user-attachments/assets/e4f14e1f-cede-4b3b-addb-dc2297467ecd)

## Second Symptome
- commande : depuis le manager, netstat -nltpu
- résultat: les port en écoute présent dans le serveur
- conclusion: on voit que les port requit pour la communication pour le docker swarm `2377, 4789 et 7946` sont présent et en écoute sur le port tcp 

![image](https://github.com/user-attachments/assets/2186e936-7c40-4655-a35a-37bf3b4250eb)


## Troisième  Symptome
- commande : depuis le worker, ` nc -zv 54.36.182.207 2377`
- resultat: Timeout, la connexion à échouer
- conclusion : La connexion n'est pas autorisé
![image](https://github.com/user-attachments/assets/5cf814b3-17c1-4e03-bc5b-8f460cfc55f8)

## Quatrième Symptome
  (note: je fais tout depuis windows donc pour ce faire, j'ai du recupere les paquets, mettre les réponses dans un fichier et les transférer vers mon pc pour les ouvrir depuis wireshark séparemment)


- commande: docker swarm join --token et wireshark depuis le worker, `sudo tcpdump -i ens3 'port 2377 or port 7946 or port 4789' -w swarm-capture.pcap`
- resultat: Paquets SYN et Retransmission TCP (secondaire -> principale), plusieurs connexion sans réponses du vps principale,
- conclusion:  paquets sont bloqué sur le chemin

![image](https://github.com/user-attachments/assets/cc37d7fc-9f1e-497e-a656-63cd6fd68583)

## Cinquième Symptome
- commande: docker info
- resultat: Swarm error, DeadlineExceeded, communication échoué, le délai à été dépassé
- conclusion : pas de réponse du coté du manager

![image](https://github.com/user-attachments/assets/0488dde0-2450-45a1-8539-0a85f95c8432)

## Sixième Symptome
- commande: depuis le vps principale, `sudo tail -f /var/log/ufw.log`
- résultat:  Requetes TCP vers le port 2377 bloquées (UFW BLOCK)
- conclusion: il essaie de rejoindre le swarm du manager via le port 2377 mais celui ci est fermé sur le firewall du manager

![image](https://github.com/user-attachments/assets/2cb8631b-c9fd-4dd8-801d-b7d3a80f81d1)

# 3. Explication du problème 
## Le bug

Le pare feu sur le VPS principale ne laisse pas passer les connexions entrantes sur le port TCP 2377, requis par Docker Swarm pour les communications de contrôle. 

## Explication 

Quand le worker tente de rejoindre le swarm, il doit établir une connexion TCP avec le manager sur ce port. Cette connexion échoue silencieusmeent à cause du pare-feu, d'où le message d'errer avec timeout.

Dans la page officiel sur le tutoriel du docker Swarn, il explique les prérequis à avoir notamment les port qui doivent être disponible pour le Swarn à savoir :
- 2377 pour la communication Swarn
- 7946 pour le gossip 
- 4789 pour l'Overlay

voire [tutoriel](https://docs.docker.com/engine/swarm/swarm-tutorial/) pour plus de détails
 
# 4. Correction du bug

1. Depuis le manager, ouvrir les ports nécessaires:

```
sudo ufw allow 2377/tcp
sudo ufw allow 7946/tcp
sudo ufw allow 7946/udp
sudo ufw allow 4789/udp
```
2. Sur le worker, si vous avez tenté de rejoindre le swarm et que cela à échoué, quitté d'abord le node `docker swarm leave` et ensuite retenter de vous connecter `docker swarj join --token "un_truc_long" ip_vps_principale:port`

# 5. Validation

## Procédure et vérification

1. Netcat depuis le worker
- commande: `nc -zv <manager_ip> 2377`
- resultat attendu: Connection succeeded!
![image](https://github.com/user-attachments/assets/b77f20e1-a2a1-4f01-b2d7-0669ffd98bf0)

2.Rejoindre le swarm
- commande: `docker swarm join --token ...`
- resultat attendu: `This node joined a swarm as a worker.`
![image](https://github.com/user-attachments/assets/af9bedd3-745c-4418-a1a8-0f0c55bfbdc7)

3. Les nodes
depuis le vps principale
- commande: `docker node ls`
- resultat attendu: le worker "worker_hassan" est "ready" et actif
![image](https://github.com/user-attachments/assets/87126e1a-757f-417b-ae7a-e16786e8f076)

4. Wireshark
- commande: voire les paquets wireshark pour les port port 2377 or port 7946 or port 4789
- résultat attendu: on voit des retour depuis le vps principal vers le secondaire, il y a bel et bien un échange cette fois
![image](https://github.com/user-attachments/assets/de3223fd-e3fa-4181-8eca-13c5b91ac539)


5. Logs UFW
- commande : `sudo tail -f /var/log/ufw.log`
- resultat attendu: pas de ligne avec UFW BLOCK
![image](https://github.com/user-attachments/assets/5e64ccb0-3d0f-4624-9407-92ac8e4f8991)
- note: l'image contenu à l'infini


