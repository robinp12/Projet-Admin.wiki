Bienvenue sur le wiki de notre Projet en Administration Système et Réseaux.
Nous allons créer un réseau pour l'entreprise WoodyToys.

### Membre du groupe : 
- Van Den Dorpe Ludo
- Pestiaux Tristan
- Paquet Robin

### Missions : 
- Première mission : Créer un serveur web et un serveur DNS.
...

Nous allons configurer les serveurs sur un VPS, on s'y connecte grâce a un système Linux ou le logiciel Putty.
Premièrement, on met le VPS a jour grâce a la commande apt-get update.
Ensuite on créer une clé rsa publique et privée pour une connexion securisée en ssh.
Il a ensuite fallu installer et configurer fail2ban pour bannir certaines ip qui tentent de se connecter indéfiniment sur le vps.

Pour installer bind9 (serveur DNS) : apt-get install bind9
La configuration se passera alors dans le dossier /etc/bind/
Dans le dossier bind, il a fallu créer un fichier db.wt3.ephec-ti.be et configurer le fichier named.conf.local

Pour installer nginx (serveur web) : apt-get install nginx
La configuration se passera alors dans le dossier /etc/nginx/
Il a fallu créer les fichiers de chaque site dans le dossier "sites-available" et faire un lien avec le dossier "sites-enabled".

### Difficultés : 

Il a été difficile pour nous de comprendre comment mettre en place ces serveurs car nous n'avons jamais eu de pratique dans ce domaine. Il a donc fallu faire beaucoup de recherches sur internet pour pouvoir assimiler nos connaissances et en apprendre d'avantage, avoir quelques exemples pour ensuite corriger nos erreurs.
Ne connaissant pas les services de Docker, nous avons du apprendre de zero grâce a certaines explications sur internet.

### Problèmes : 

Le serveur DNS n’étant pas encore effectif, nous n'arrivons pas a atteindre les sites web grâce a leur nom mais ils sont accessible grâce a l'ip et le chemin pour chaque fichier de site. (ex: 51.77.145.128/wt3.ephec-ti.be/html/index.html)
Nous n'arrivons pas encore a configurer complètement les fichier DockerFile, ni Dockercompose. Nous avons besoin d'en apprendre d'avantage pour savoir comment les utiliser et configurer.
