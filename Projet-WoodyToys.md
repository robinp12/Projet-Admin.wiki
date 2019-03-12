Bienvenue sur le wiki de notre Projet en Administration Système et Réseaux.
Nous allons créer un réseau pour l'entreprise WoodToys.
- Première mission : Créer un serveur web et un serveur DNS.
...

Nous allons configurer les serveurs sur un VPS, on s'y connecte grâce a un système Linux ou le logiciel Putty.
Premièrement, on met le VPS a jour grâce a la commande apt-get update.
Pour installer bind9 (serveur DNS) : apt-get install bind9
La configuration se passera alors dans le dossier /etc/bind/
Pour installer nginx (serveur web) : apt-get install nginx
La configuration se passera alors dans le dossier /etc/nginx/

