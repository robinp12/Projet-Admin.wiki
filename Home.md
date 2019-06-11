Bienvenue sur le wiki de notre Projet en Administration Système et Réseaux.
Nous allons créer un réseau pour l'entreprise WoodyToys.
### Liens DockerHub : 
- https://hub.docker.com/u/he201609

### Liens WoodyToys : 
- http://www.wt3.ephec-ti.be/
- http://b2b.wt3.ephec-ti.be/
### Membre du groupe : 
- Van Den Dorpe Ludo
- Pestiaux Tristan
- Paquet Robin

### Missions : 
- Mission 1 : Serveur web et serveur DNS.
- Mission 2 : Serveur mail.
- Mission 3 : VoIP.

### Utilisation du VPS :
Nous avons configuré les serveurs grâce a des VPS, on peut s'y connecter avec un système Linux ou le logiciel Putty (que nous allons utiliser).
Premièrement, il faut mettre le VPS a jour, qui se fait grâce a la commande 'apt-get update'.
Nous avons ensuite installé la mise a jour 16.04 d'Ubuntu grâce a la commande 'do-release-upgrade'.

### Sécurisation du VPS : 
Nous avons créé une clé rsa publique et privée grâce au logiciel PuttyGen pour une connexion plus sécurisée en ssh.
Nous avons installé la clé publique dans le dossier '~/.ssh' et nous utilisons la clé privée pour nous connecter avec le logiciel Putty.
Nous avons aussi installé et configuré fail2ban pour bannir les ip qui tentent de se connecter indéfiniment sur le VPS de manière frauduleuse 
### Schéma réseau du prototype : 
 ![](https://raw.githubusercontent.com/robinp12/Projet-Admin/master/sch%C3%A9mas/WoodyToys.png)

### Schéma réseau de l'infrastructure WoodyToys : 
![](https://raw.githubusercontent.com/robinp12/Projet-Admin/master/sch%C3%A9mas/WoodyToysVps.png)
