# Schéma d'une session de base

![](http://i.imgur.com/iIImUrz.jpg)

Les échanges se font avec les fonctions C POSIX write(...) et read(...). Les communications sont représentées par une chaîne de caractères de la forme :

> TYPE/LENGTH/SENDTIME/DATA/END

### Exemple :

> 200/21/01348201/FROM:toto/END

Les différents champs d'information pourront être récupérés grâce a un parser (analyseur syntaxique).

* TYPE : Contient un entier à 3 chiffres qui permet de déterminer la fonction du message.
* LENGTH : Contient le nombre de message a recevoir (1 si data <= 100 caractères).
* SENDTIME : Contient la date d'envoi en secondes depuis le 1er janvier 1970.
* DATA : Contient les données à envoyer.
* END : Indique la fin du message.

### ETAPE 1 : SESSION-INITIATE
Le client 1 voulant se connecter à un autre commence par envoyer un message SESSION-INITIATE contenant son nom. Le message est du type:

> 200/21/01348201/FROM:toto/END

### ETAPE 2 : SESSION-ACCEPT
Le client 2 lui répond alors par un message SESSION-ACCEPT avec son propre nom. Le message est du type:

> 201/21/01348201/FROM:tata/END

### ETAPE 3 : SESSION-CONFIRMED
Pour finir, le client 1 lui répond par un message SESSION-CONFIRMED avec son nom. Le message est du type:

> 202/21/01348201/FROM:toto/END

Après ces trois étapes, les échanges peuvent commencer.

Quand le client 1 est déjà connecté au client 2, le programme gère en interne le fait que cette connexion existe déjà. Cependant, pour plus de sécurité, si le client 1 force une deuxième connexion avec le client 2, ce dernier envoie un message d'erreur SESSION_DENIED.

### LONGUEUR MESSAGE:
On ne peut réceptionner des messages infiniment long, même si TCP le permet au niveau réseau. Nous devons donc définir une taille des messages envoyé, et si ceux si la dépasse, couper le message en plusieurs parties.
On définit alors les constantes WRITE_SIZE=100 et MSG_SIZE=125, la taille de MSG_SIZE est plus grande, cela permet de rajouter les champs TYPE/LENGHT...