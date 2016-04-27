# Type message

Voici la liste des codes qui font référence à la partie TYPE dans une trame.

### MESSAGES ###
* 100 : NORMAL_MESSAGE
* 102 : TRANSFER_MESSAGE

### CONNEXIONS ###
* 200 : SESSION_INITIATE
* 201 : SESSION_ACCEPT
* 202 : SESSION_CONFIRMED

* 203 : TRANSFER_INITIATE
* 204 : TRANSFER_ACCEPT
* 205 : TRANSFER_BEGIN

### DECONNEXIONS ###
* 300 : SESSION_DENIED (connection denied : too many clients online)
* 301 : SESSION_DENIED (connection denied : user already connected)
* 302 : SESSION_DENIED (connection denied : refused by distant client)
* 303 : SESSION_END
* 304 : SESSION_ABORTED (non implémenté)

* 305 : TRANSFER_REFUSED
* 306 : TRANSFER_CANCELLED (non implémenté)
* 307 : TRANSFER_ABORTED (non implémenté)
* 308 : TRANSFER_END

### ANNUAIRE ###
* 400 : SERVER_INIT
* 401 : SERVER_CONFIRM
* 402 : REQUEST_CONTACT
* 403 : REQUEST_ANSWERED
* 404 : ERASE_CONFIRMED
* 410 : SERVER_ERROR (Client with similar username is already connected)
* 411 : REQUEST_ERROR (Client with username requested is not online)

### VOCAL ###
* 500 : VOCAL_BEGIN
* 501 : VOCAL_MSG
* 502 : VOCAL_END

### RUPTURE ###
* 600 : PING
* 601 : PONG