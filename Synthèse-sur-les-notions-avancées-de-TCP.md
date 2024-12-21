TCP est un protocole de transport fiable. Il commence avec un three-way handshake pour établir la connexion entre le client et le serveur. Le client envoie un SYN, le serveur répond par SYN/ACK, et le client répond avec un ACK pour dire que la connexion est établie. Ces étapes permettent de synchroniser les numéros de séquence des deux côtés.

Ensuite, chaque segment TCP a un numéro de séquence et un numéro d’acquittement pour suivre les données et vérifier qu’elles arrivent dans le bon ordre. Si un segment est perdu, le récepteur peut demander une retransmission grâce aux numéros d’acquittement. Chaque segment contient aussi une somme de contrôle pour vérifier l’intégrité des données. Si l’intégrité n’est pas bonne, le récepteur renvoie une erreur et demande la retransmission.

Quand un segment est perdu, TCP utilise un mécanisme de temporisation. L’émetteur attend un certain temps pour recevoir l’ACK du segment, et si ça ne vient pas, il renvoie le segment. Fast Retransmit permet de retransmettre immédiatement un segment dès que trois ACKs en double arrivent, donc sans attendre que le timer expire.

Le contrôle de flux est aussi important. Chaque segment indique la taille du tampon de réception du récepteur. L’émetteur ajuste alors la quantité de données envoyées pour éviter de saturer le récepteur.

Concernant la congestion, le protocole utilise le Slow Start. Au début, la fenêtre de congestion est petite, et elle augmente rapidement à chaque ACK reçu. Quand la fenêtre atteint un certain seuil, la croissance devient plus lente grâce à Congestion Avoidance. Si la congestion est détectée (par la perte de paquets), la fenêtre est réduite pour limiter l’envoi de données.

Enfin, ECN permet de signaler la congestion avant qu’il y ait une perte de paquets. Cela permet à TCP d’ajuster la fenêtre de congestion plus tôt, évitant ainsi les pertes.