La configuration de spamAssassin se fait dans le fichier /etc/default/spamassassin/
Les fichiers de configuration du service mail se situent dans /etc/dovecot/ et /etc/postfix/
Plus précisément :
- La configuration d'utilisateur/ajout d'email, mot de passe : dovecot/dovecot-users
- L'activation des services IMAP et POP3 : dovecot/conf.d/10-master.conf