# Introduction

Le protocole TCP (Transmission Control Protocol) est l'un des protocoles fondamentaux des réseaux modernes, garantissant une communication fiable et efficace entre les appareils connectés. Cette synthèse explique deux aspects de TCP : la fiabilité de la transmission (TRANSP-1) et le contrôle de congestion (TRANSP-2). Ces mécanismes assurent non seulement que les données sont correctement transmises et reçues, mais également que le réseau reste stable et performant même en période de forte utilisation.

---

# 1. Fiabilité de la Transmission (TRANSP-1)

Le protocole TCP (Transmission Control Protocol) garantit un transport fiable des données grâce à plusieurs mécanismes qui assurent la transmission ordonnée et sans perte :


## 1.1 Établissement de la Connexion (Three-Way Handshake)

1. **Le client envoie un SYN** : Le client initie la connexion en envoyant un paquet SYN avec un numéro de séquence initial (ISN).

2. **Le serveur répond par un SYN-ACK** : Le serveur confirme la réception en envoyant un SYN-ACK avec son propre numéro de séquence et un ACK pour le numéro du client.

3. **Le client envoie un ACK** : Le client termine l'échange en envoyant un ACK pour confirmer la réception du SYN-ACK du serveur.

Ce processus synchronise les numéros de séquence et assure que les deux parties sont prêtes à échanger des données.
### Exemple 


![IONOS : https://www.ionos.fr/digitalguide/serveur/know-how/presentation-de-tcp/](https://github.com/user-attachments/assets/582aaf89-5d3c-479c-913d-40e297e42e69)
IONOS : https://www.ionos.fr/digitalguide/serveur/know-how/presentation-de-tcp/

## 1.2 Numéros de Séquence et Accusés de Réception (ACK)   
Chaque paquet TCP contient un numéro de séquence, qui indique la position du premier octet des données envoyées dans le flux. Par exemple, si l'émetteur envoie des données de l'octet 1 à l'octet 100, le numéro de séquence du premier paquet sera 1. Si l'émetteur envoie ensuite un autre paquet contenant les octets 101 à 200, le numéro de séquence sera 101.

Le numéro d'ACK (Accusé de Réception) est envoyé par le récepteur pour signaler le prochain octet attendu. Par exemple, si le récepteur a correctement reçu les octets jusqu'à 100, il envoie un ACK avec le numéro 101 pour indiquer qu'il attend le paquet contenant l'octet 101. Ce système permet un suivi précis des données et une détection rapide des pertes de paquets. Si l'émetteur ne reçoit pas l'ACK attendu dans le délai imparti, il retransmet le paquet manquant.

### Exemple
Si l'émetteur envoie les paquets A (numéro de séquence 1-100), B (101-200), et C (201-300), et que le récepteur reçoit A et B mais perd C, il enverra un ACK avec le numéro 201, indiquant qu'il attend le paquet C. Si l'émetteur ne reçoit pas cet ACK, il retransmettra C.

## 1.3 Somme de Contrôle (Checksum) 
Le checksum dans TCP est utilisé pour vérifier l'intégrité des données transmises. Lors de l'envoi, un checksum est calculé sur les données du paquet et placé dans l'en-tête. Le récepteur, à son tour, recalcule cette somme sur les données reçues. Si les deux sommes correspondent, cela signifie que les données sont intactes. Si elles ne correspondent pas, une erreur de transmission est détectée, ce qui indique que les données ont été corrompues pendant la transmission. Dans ce cas, le récepteur peut demander une retransmission du paquet.

### Exemple
Supposons que l'émetteur envoie un paquet avec les octets `0x45 0x23 0x78 0xAC`. Le checksum est calculé et ajouté à l'en-tête. Si, pendant la transmission, un octet est corrompu et devient `0x46` à la place de `0x45`, le récepteur recalculera le checksum sur les octets reçus. Si la somme ne correspond pas, une erreur sera détectée et le paquet sera rejeté, entraînant une retransmission.

## 1.4 Temporisation et Retransmission 
TCP utilise un mécanisme de temporisation pour retransmettre les paquets non confirmés. Lorsqu'un paquet est envoyé, un timer est démarré, et si l'accusé de réception (ACK) pour ce paquet n'est pas reçu dans un délai basé sur le Round Trip Time (RTT), le paquet est retransmis. Par exemple, si l'émetteur envoie un paquet avec le numéro de séquence 101, il attend un ACK dans un délai de 100 ms. Si l'ACK n'arrive pas dans ce délai, le paquet est retransmis.

En cas de détection de perte de paquet, TCP utilise un mécanisme appelé retransmission rapide (Fast Retransmit). Lorsqu'un récepteur détecte un paquet manquant, il envoie des ACKs en double pour le dernier paquet reçu, ce qui indique à l'émetteur que la transmission est incomplète. Après la réception de trois ACKs en double, l'émetteur active le mécanisme Fast Retransmit et retransmet immédiatement le paquet perdu, sans attendre que le timer expire. Cela réduit le délai de retransmission et améliore l'efficacité de la communication.

### Exemple 
Si l'émetteur envoie les paquets A, B, C et D, et que le paquet C est perdu, le récepteur enverra un ACK pour A, puis pour B, et trois ACKs en double pour D. Dès que l'émetteur reçoit ces trois ACKs en double, il retransmet immédiatement le paquet C sans attendre la fin du timer.

## 1.5 Window Size :  
Le mécanisme de window size (taille de fenêtre) dans TCP permet de gérer la congestion du réseau et d'éviter la surcharge du tampon de réception du récepteur. Le champ Window Size dans l'en-tête TCP signale à l'émetteur la quantité maximale de données que le récepteur peut gérer à un moment donné. Par exemple, si la taille de fenêtre du récepteur est 500 octets, l'émetteur peut envoyer jusqu'à 500 octets de données sans attendre d'ACK.

Cela permet de réguler le flux de données et de s'assurer que l'émetteur ne surcharge pas le récepteur. Si le récepteur a un tampon de 500 octets et que 300 octets ont déjà été reçus, la fenêtre de réception sera de 200 octets, ce qui signifie que l'émetteur peut encore envoyer 200 octets supplémentaires avant de recevoir un nouvel ACK.

### Exemple :  
Si la fenêtre de réception du récepteur est de 1000 octets, l'émetteur peut envoyer des paquets de données jusqu'à ce qu'il atteigne cette limite. Une fois que l'émetteur a reçu un ACK et que le récepteur a de nouveau de l'espace dans son tampon, la fenêtre se met à jour et l'émetteur peut envoyer plus de données.

---

# 2. Contrôle de Congestion (TRANSP-2)

Le contrôle de congestion dans TCP vise à éviter la surcharge des réseaux en adaptant dynamiquement la vitesse de transmission en fonction des conditions du réseau. Plusieurs mécanismes sont utilisés :


## 2.1 Slow Start  
Au début de la transmission, la taille de la fenêtre de congestion est très petite, souvent initialisée à un seul segment (par exemple, 1 ou 2 MSS – Maximum Segment Size). À chaque fois que l'émetteur reçoit un accusé de réception (ACK), la taille de la fenêtre de congestion augmente exponentiellement. Cela permet d'envoyer rapidement des données lorsque le réseau semble stable.

### Exemple 
Si la taille initiale de la fenêtre de congestion est 1 segment (MSS), après le premier ACK reçu, la taille de la fenêtre augmente à 2 segments. Ensuite, après chaque ACK, elle double encore : 4 segments, puis 8, et ainsi de suite, jusqu'à ce que le seuil ssthresh (seuil de congestion) soit atteint.


## 2.2 Congestion Avoidance  
Lorsque la taille de la fenêtre de congestion atteint le seuil ssthresh, la croissance de la fenêtre devient linéaire, au lieu d'exponentielle, pour éviter une surcharge rapide du réseau. Cela permet de stabiliser le flux de données en ralentissant l'augmentation de la fenêtre.

### Exemple  
Supposons que le seuil de congestion ssthresh soit de 16 segments. Dès que la taille de la fenêtre atteint 16 segments, elle commence à croître plus lentement, par exemple, d'un segment supplémentaire par chaque ACK reçu (augmentation linéaire). Cela permet de contrôler la quantité de données envoyées dans le réseau, évitant une congestion soudaine.

## 2.3 Fast Retransmit et Fast Recovery

Lorsque TCP détecte la perte d'un paquet (généralement via trois ACKs en double), il active immédiatement le mécanisme de **Fast Retransmit** pour retransmettre le paquet perdu sans attendre l'expiration du timer. Cependant, cette retransmission seule ne suffit pas à résoudre la congestion. C'est pourquoi le mécanisme de **Fast Recovery** prend immédiatement le relais. Il ajuste la taille de la fenêtre de congestion pour éviter de surcharger le réseau pendant la phase de récupération, permettant ainsi à la transmission de continuer de manière contrôlée jusqu'à ce que la congestion soit résolue. Ces deux mécanismes agissent donc de manière complémentaire : Fast Retransmit permet une réaction rapide à la perte de paquets, tandis que Fast Recovery stabilise le flux de données pour éviter une nouvelle congestion.

###Exemple
Si l'émetteur envoie les paquets A, B, C, D et que le paquet C est perdu, le récepteur envoie des ACKs en double pour le dernier paquet correctement reçu (par exemple, un ACK pour B, suivi de deux autres ACKs identiques). Lorsque l'émetteur reçoit trois ACKs en double, il active immédiatement **Fast Retransmit** pour renvoyer le paquet C. Ensuite, **Fast Recovery** ajuste la fenêtre de congestion, généralement en la réduisant de moitié, pour éviter un envoi excessif de nouveaux paquets pendant la phase de récupération. Cela permet de maintenir un équilibre entre performance et stabilité du réseau.


## 2.4 ECN (Explicit Congestion Notification)
L'ECN permet aux routeurs de signaler la congestion imminente dans le réseau avant que la perte de paquets ne se produise. Cela permet à TCP de réduire de manière proactive la taille de la fenêtre de congestion pour éviter une surcharge. Lorsqu'un routeur détecte la congestion, il marque les paquets avec un signal ECN, qui est ensuite envoyé à l'émetteur pour qu'il réduise la taille de la fenêtre de congestion.

### Exemple  
Supposons que des paquets soient envoyés via un réseau avec ECN activé. Si un routeur détecte une congestion imminente, il marque les paquets avec un signal ECN. L'émetteur, en recevant ces paquets marqués, réduit immédiatement la taille de sa fenêtre de congestion pour éviter la perte de paquets et prévenir la surcharge du réseau, sans attendre que des paquets soient réellement perdus.

---

# Conclusion

Le protocole TCP repose sur des mécanismes multiples pour garantir une transmission fiable et pour gérer efficacement la congestion du réseau. Grâce à des techniques telles que le Three-Way Handshake, les numéros de séquence, la retransmission rapide, l'ECN, … TCP s'assure que les données circulent de manière ordonnée, sécurisée et optimale.


