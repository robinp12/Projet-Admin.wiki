Pour pouvoir lancer un serveur mail, il faut utiliser les services Dovecot et de PostFix.
Pour l'installation de postfix, il suffit de lancer la commande suivante : 'apt-get install postfix' et suivre la procédure.
Pour celle de Dovecot, il suffit de lancer la commande suivante : 'apt-get install dovecot'
Commande pour installer SpamAssassin : apt-get install spamassassin spamc
SpamAssassin est nécessaire pour contrer les spams d'email.

Un serveur mail nécessite plusieurs protocoles pour fonctionner : 
* POP/IMAP : Protocole permettant d'aller récupérer son courrier sur un serveur distant.
* SMTP : Protocole standard permettant de transférer le courrier d'un serveur à un autre en connexion point à point.

Le DNS est aussi nécessaire pour la traduction de l'adresse mail.