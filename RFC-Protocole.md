# # # # Schéma d'une session de base


******************REFAIRE SCHEMA******************

Les échanges se font avec les fonctions C POSIX write(...) et read(...). La forme de ses communications est une chaîne de caractères de la forme :

> > > > > > > > > TYPE/LENGTH/SENDTIME/DATA/END

### ### ### ### Exemple :

> > > > > > > > > > > > 200/21/01348201/FROM:toto@insa-cvl.fr/END

Les différents champs d'information pourront être récupérés grâce a un parser (analyseur syntaxique).

TYPE : Contient un entier a 3 chiffres qui permet de déterminer la fonction du message.
LENGTH : Contient la taille de DATA.
SENDTIME : Contient la date d'envoi en secondes depuis le 1er janvier 1970.
DATA : Contient les données a envoyer.
END : Indique la fin du message.

### ### ### ### ### ### ETAPE 1 : SESSION-INITIATE
Le client 1 voulant se connecter a un autre envoie d'abord un message SESSION-INITIATE contenant son nom. Le message est du type:

> > > > > > > > > > > > 200/21/01348201/FROM:toto/END

### ### ### ### ### ### ETAPE 2 : SESSION-ACCEPT
Le client 2 lui répond alors par un message SESSION-ACCEPT avec son nom. Le message est du type:

> > > > > > > > > > > > 201/21/01348201/FROM:tata/END

### ### ### ### ### ### ETAPE 3 : SESSION-CONFIRMED
Le client 1 lui répond par un message SESSION-CONFIRMED avec son nom. Le message est du type:

> > > > > > > > > > > > 202/21/01348201/FROM:toto/END

Après ces trois étapes, les échanges peuvent commencer.

Si le client 1 est déjà connecté au client 2, le programme gère en interne le fait que cette connexion existe déjà. Mais pour plus de sécurité, si le protocole prévoit cette erreur et si malgré tout le client 1 force une deuxième connexion avec le client 2, celui-ci envois un message d'erreur SESSION_DENIED.