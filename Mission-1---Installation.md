
La ligne de commande pour installer le container qui contient bind9 (serveur DNS) : 
 'sudo docker run -p 53:53 -p 53:53/udp -d he201609/dns:fin'

Il faut ouvrir le port 53 en udp/tcp
***
Pour installer nginx (serveur web) :'sudo docker run -p 80:80 -d he201609/web:fin'

Grâce à ces deux commandes, nous lançons les deux services DNS et web.                            
La page principale du site Woodytoys (statique) est accessible grâce à ce lien : http://www.wt3.ephec-ti.be/                                                                  
La page b2b du site WoodyToys en PHP (dynamique) est accessible grâce à ce lien : http://b2b.wt3.ephec-ti.be/                                                                  
La page intranet n’étant pas accessible à l’extérieur du réseau, nous ne pouvons pas y accéder. (http://intranet.wt3.ephec-ti.be)                                                                 
Nous avons réussi à créer les clés SSL pour les certificats de chaque pages mais n'arrivant pas à les intégrer/lier aux pages correspondantes, nous n'avons pas pu proposer nos sites en HTTPS.