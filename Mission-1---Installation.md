
La ligne de commande pour installer le container qui contient bind9 (serveur DNS) : 
 'sudo docker run -p 53:53 -p 53:53/udp -d he201609/dns:fin'

Il faut ouvrir le port 53 en udp/tcp


Pour installer nginx (serveur web) : apt-get install nginx
'sudo docker run -p 80:80 -d he201609/web:fin'
