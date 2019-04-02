Pour installer bind9 (serveur DNS) : apt-get install bind9

La ligne de commande pour lancer le container DNS : 
'sudo docker run -p 53:53 -p 53:53/udp -d dns5'
Il faut ouvrir les ports 53 en udp/tcp


Pour installer nginx (serveur web) : apt-get install nginx
