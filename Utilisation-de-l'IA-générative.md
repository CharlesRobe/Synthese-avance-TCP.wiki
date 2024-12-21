Conversation chatGPT :https://chatgpt.com/share/676706b3-075c-8010-88a2-d173a7bba1a2

Je lui ai demandé de me donner des recherches Google à effectuer pour me faciliter la tâche. J'ai utilisé celles qui étaient générales et non celles qui ciblaient directement un sujet précis (par exemple, celle-ci ne correspondait pas à mes critères : "Fenêtre glissante TCP : fonctionnement et avantages").

prompt :

`donne moi des recherches google a faire pour avoir des infos sur Expliquer comment il est possible de réaliser un transport fiable au niveau de la couche transport et montrer comment TCP met cela en pratique concrètement et sur Expliquer la problématique de la congestion et comment TCP propose un mécanisme de contrôle de congestion`

Je ne sais pas vraiment si cela m'a fait gagner du temps, mais je trouve plus agréable de savoir directement quoi chercher pour commencer.

Ensuite, j'ai rédigé un brouillon des différents points que je voulais aborder et je l'ai fourni en précisant de l'améliorer tout en conservant les idées principales.
prompt :

`Est-ce que tu peux me mettre ces idées sous formes de textes professionnel.
Pour l'écrire prend le role d'une étudiant qui montre qu'il maitrise la matière et le prouve. Malgré cela utilise seulement ce qu'il y a dans le texte et ne rajoute pas d'élément ;
Établissement de la connexion : Le client envoie un paquet SYN, le serveur répond avec un SYN-ACK, et le client renvoie un ACK pour établir la connexion et synchroniser les numéros de séquence.
Numéros de séquence et accusés de réception : Chaque paquet contient un numéro de séquence qui identifie la position du premier octet des données envoyées et un accusé de réception (ACK) qui indique le prochain octet que le récepteur attend. Cela permet de suivre les données et de gérer les pertes.
Somme de contrôle : C'est une vérification d'intégrité des données envoyées. Si la somme ne correspond pas, cela indique qu'il y a une erreur et que les données doivent être renvoyées.
Temporisation et retransmission : Si l'émetteur ne reçoit pas d'ACK dans un délai donné, il retransmet le paquet. Le délai est calculé en fonction du RTT (Round Trip Time), et le mécanisme de retransmission rapide (Fast Retransmit) permet de retransmettre immédiatement un paquet dès que trois ACKs en double sont reçus.
Contrôle de flux : Le récepteur informe l'émetteur de la taille de son tampon de réception. L’émetteur ajuste la quantité de données envoyées en fonction de cette information pour éviter de surcharger le récepteur.
Compétence Congestion :
Slow Start : La fenêtre de congestion commence petite et augmente de façon exponentielle à chaque ACK reçu. Cela permet de tester progressivement la capacité du réseau sans risquer de l'encombrer.
Congestion Avoidance : Une fois qu'un seuil est atteint, la fenêtre de congestion augmente de manière plus lente (linéaire) pour éviter de surcharger le réseau.
Fast Retransmit et Fast Recovery : Si un paquet est perdu, Fast Retransmit permet de retransmettre immédiatement ce paquet dès que trois ACKs en double sont reçus. Fast Recovery permet de réduire temporairement la fenêtre de congestion afin de limiter l'envoi de nouvelles données jusqu'à ce que la congestion soit gérée.
ECN (Explicit Congestion Notification) : Ce mécanisme permet aux routeurs de signaler la congestion avant qu'il y ait des pertes de paquets, ce qui permet à TCP de réagir plus rapidement en ajustant la fenêtre de congestion.`

Ce point est vraiment utile, car il me permet d'avoir une base correcte pour commencer. J'ai juste eu besoin de faire quelques corrections et j'avais une bonne mise en page. Ensuite, il a enrichi les sections, précisé certains points, rectifié d'autres et ajouté des exemples, ce qui m'a permis d'obtenir une version finale.

J'ai ensuite soumis cette version finale en demandant à l'IA de jouer le rôle d'un professeur chargé d'évaluer le travail. 
Prompt :

`Maintenant prend le role d'un prof. Un eleve qui doit faire ceci : [eval. avancée] Synthèse sur les notions avancées de TCP
Description du travail
De manière individuelle, vous effectuez une recherche documentaire sur les notions TCP avancées et rédigez une synthèse sur le sujet. Cette synthèse peut couvrir un seul ou les deux aspects suivants, en fonction des AAs que vous visez :
TRANSP-1 : Les mécanismes mis en oeuvre pour garantir la fiabilité de la transmission
TRANSP-2 : Les mécanismes de contrôle de congestion
La synthèse doit être de qualité professionnelle

Cette synthèse présente les mécanismes avancés du protocole TCP, en se concentrant sur deux aspects principaux : la fiabilité de la transmission (TRANSP-1) et le contrôle de congestion (TRANSP-2).` [Je ne met pas la synthèse pour ne pas prendre de place mais elle est présente dans la conversation chatGPT]

L'IA m'a alors rappelé d'ajouter une introduction et une conclusion, et de retravailler la partie Fast Retransmit et Fast Recovery. Après avoir appliqué ces recommandations, j'ai soumis une version finale corrigée. Certaines remarques supplémentaires ont été faites, mais je les ai jugées non nécessaires par rapport à mon travail.

Je trouve que l'IA m'a été très utile pour ce travail et pourrait l'être encore plus si je préparais une base spécifique pour la correction des travaux, en fournissant des exemples de travaux précédemment corrigés. Cependant, cela demanderait un investissement en temps conséquent.

