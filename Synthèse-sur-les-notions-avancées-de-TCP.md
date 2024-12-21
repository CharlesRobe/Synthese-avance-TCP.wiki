### **Fiabilité et Contrôle de Congestion dans TCP : Mécanismes et Fonctionnement**

Le protocole **TCP (Transmission Control Protocol)** est conçu pour offrir un transport fiable des données au niveau de la couche transport du modèle OSI. Pour cela, plusieurs mécanismes sont mis en place afin de garantir une transmission cohérente, ordonnée et sans perte.

#### **1. Établissement de la Connexion (Three-Way Handshake)**  
L’établissement de la connexion TCP repose sur un échange en **trois étapes** appelé **Three-Way Handshake** :  
- **SYN** : Le client envoie un paquet SYN au serveur pour indiquer son intention de se connecter.  
- **SYN-ACK** : Le serveur répond avec un paquet SYN-ACK pour confirmer la réception du SYN et synchroniser ses numéros de séquence.  
- **ACK** : Enfin, le client envoie un ACK pour confirmer la réception du SYN-ACK.  

Cette séquence permet d'établir une connexion fiable en s'assurant que les deux parties sont prêtes à échanger des données et que les numéros de séquence sont correctement synchronisés.

#### **2. Numéros de Séquence et Accusés de Réception (ACK)**  
Chaque paquet TCP transporte un **numéro de séquence** représentant la position du **premier octet** des données envoyées. De plus, le récepteur utilise un **accusé de réception (ACK)** pour signaler le prochain octet attendu.  
Ce mécanisme assure :  
- Un suivi précis des paquets envoyés.  
- Une détection rapide des pertes ou désordres dans les transmissions.

#### **3. Somme de Contrôle (Checksum)**  
La **somme de contrôle** est une valeur calculée sur les données du paquet. À la réception, le récepteur recalculera cette somme et la comparera avec celle envoyée. Si elles ne correspondent pas, cela indique une **erreur d'intégrité**, et les données devront être retransmises.

#### **4. Temporisation et Retransmission**  
TCP utilise un mécanisme de **temporisation et de retransmission** pour assurer la réception des paquets :  
- Si un **accusé de réception (ACK)** n'est pas reçu dans un délai basé sur le **RTT (Round Trip Time)**, le paquet est retransmis.  
- En cas de perte détectée par trois **ACKs en double**, le mécanisme de **Fast Retransmit** déclenche immédiatement la retransmission du paquet concerné, évitant d'attendre l'expiration du temporisateur.

#### **5. Contrôle de Flux**  
Le **contrôle de flux** permet au récepteur d'éviter la surcharge de son **tampon de réception**. Grâce au champ **Window Size**, le récepteur informe l’émetteur de la quantité maximale de données qu’il peut recevoir. L’émetteur ajuste alors dynamiquement la taille de la fenêtre d’envoi pour ne pas saturer le tampon.

---

### **6. Gestion de la Congestion dans TCP**  
La congestion est une problématique majeure sur les réseaux. TCP implémente plusieurs mécanismes pour la contrôler efficacement :

- **Slow Start** : Au début de la transmission, la fenêtre de congestion démarre avec une petite taille et augmente de façon **exponentielle** à chaque accusé de réception (ACK). Cela permet de tester progressivement la capacité du réseau sans risquer de l'encombrer.

- **Congestion Avoidance** : Une fois qu’un **seuil prédéfini (ssthresh)** est atteint, la croissance de la fenêtre devient **linéaire** plutôt qu'exponentielle, stabilisant ainsi le flux de données.

- **Fast Retransmit et Fast Recovery** : Lorsqu'un paquet est détecté comme perdu grâce à trois **ACKs en double**, **Fast Retransmit** retransmet immédiatement le paquet concerné. Ensuite, **Fast Recovery** réduit temporairement la taille de la fenêtre de congestion pour limiter l'envoi de nouvelles données jusqu'à ce que le réseau retrouve un état stable.

- **ECN (Explicit Congestion Notification)** : Ce mécanisme permet aux **routeurs** de signaler une congestion imminente avant qu'une perte de paquets ne se produise. Ainsi, TCP peut ajuster sa fenêtre de congestion de manière proactive et éviter une dégradation sévère des performances.

Ces mécanismes, lorsqu'ils sont combinés, permettent à TCP d'assurer un **transport fiable et efficace** des données tout en minimisant les effets négatifs liés à la congestion réseau.