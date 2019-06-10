La configuration de Bind9 se fait dans le dossier '/etc/bind/'

Dans le dossier /bind, il a fallu créer :
- Le fichier 'db.wt3.ephec-ti.be' pour configurer le site web en générale
- Le fichier 'db.intra.wt3.ephec-ti.be' pour la configuration de l'intranet et 

Configurer : 
- le fichier 'named.conf.options'
- le fichier 'named.conf.local'
- le fichier 'named.conf.default-zones'

Dans la DockerFile, nous avons précisé la copie de tous ces fichiers dans le dossier '/etc/bind/'
***
La configuration de Nginx se fera alors dans le dossier /etc/nginx/
Il a fallu créer les fichiers de chaque site dans le dossier "sites-available" et faire un lien avec le dossier "sites-enabled".