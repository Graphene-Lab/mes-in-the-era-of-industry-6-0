# Chapitre 9 --- La forme des données

Dans l'atelier de mise en bouteille d'Acque Alpina, dans le Trentin, il y a un écran au bout de la ligne qu'Irene Dallago appelle le mur des nombres. C'est un grand moniteur monté à hauteur des yeux à côté du palettiseur, et il affiche environ quarante valeurs dans une grille, chacune avec un nom de balise, une valeur actuelle et un petit carré vert sauf si quelque chose ne va pas. Vingt-quatre mille bouteilles par heure défilent devant lui. La ligne est bruyante, la lumière est blanche, et l'écran est la seule chose dans l'atelier qui ne bouge pas.

J'ai passé un après-midi devant lui avec une impression de la liste des balises de l'historien, qui fait quatre cents pages, et j'ai joué à un jeu que je recommande à quiconque veut comprendre pourquoi les projets d'intégration échouent. J'ai pointé une balise et demandé ce qu'elle mesurait. La plupart du temps, Irene le savait. Parfois non, et elle appelait le technicien de maintenance, et lui le savait. Deux fois, nous avons dû appeler quelqu'un qui avait pris sa retraite.

La balise qui a mis fin au jeu s'appelait `AI_1047`. Elle se trouvait au milieu d'un groupe d'entrées analogiques sur la ligne de carbonatation, et sa valeur était zéro. Elle était zéro depuis longtemps. Irene pensait que c'était un transmetteur de pression. Le journal de maintenance, qui est un tableur tenu par le technicien et réconcilié pour la dernière fois en 2019, disait que le transmetteur sur cette boucle avait été remplacé en 2018 et que le nouveau avait été câblé sur une entrée différente, et que l'ancien canal avait été laissé dans le programme parce que le supprimer nécessitait un téléchargement, et qu'un téléchargement nécessitait un arrêt, et que l'arrêt n'avait jamais été programmé pour cette raison.

Alors `AI_1047` avait écrit un zéro chaque seconde depuis 2018. L'historien en avait conservé chacun. Huit ans, à un échantillon par seconde, font environ deux cent cinquante millions de zéros, et ils étaient stockés avec le même soin que la température du pasteurisateur, compressés dans la même archive, sauvegardés sur le même disque, et copiés chaque vendredi sur un disque que quelqu'un emporte chez lui.

J'ai posé la question évidente. « Pourquoi l'historien le garde-t-il ? »

« Parce que personne ne lui a dit de ne pas le faire », a dit Irene.

Voilà l'état des données industrielles en une phrase. L'usine ne manque pas de données. Elle manque de sens, et les deux ne sont pas la même pénurie.

## Huit ans de zéros

Les zéros sont drôles pendant environ une minute, puis ils ne le sont plus, parce qu'ils sont le symptôme d'un problème structurel qui coûte plus cher qu'aucun projet unique dans ce livre.

Un historien est une machine pour conserver des nombres. Il est très doué pour cela. Il ne sait pas ce qu'est un nombre. Il sait qu'une balise existe, qu'elle a un nom, qu'elle a un type de données, qu'elle a un horodatage, et qu'une valeur est arrivée. Il conservera la valeur que le transmetteur soit vivant, mort, déconnecté, ou qu'il signale un code de défaut comme un nombre. Il la conservera que la balise ait été renommée dans l'automate, auquel cas il garde l'ancien nom et les nouvelles valeurs, ou que le même signal physique ait été mappé sur deux balises, auquel cas il garde les deux et qu'elles divergent d'un décalage d'étalonnage dont personne ne se souvient.

J'ai vu une usine où le même débitmètre était mappé sur trois balises, et les trois étaient utilisées par trois rapports différents, et les rapports avaient divergé pendant quatre ans. Le désaccord avait été remarqué, discuté et résolu par une règle empirique : utiliser celle du rapport de production, parce que c'est celle que le client voit. Cette règle est une décision, et elle a été prise par personne, et elle vit dans la tête d'un planificateur qui prend sa retraite l'année prochaine.

Le coût de cela n'est pas le stockage. Le stockage est bon marché, et deux cent cinquante millions de zéros coûtent moins cher que la machine à café. Le coût est dans chaque analyse qui doit être dite, par une personne, laquelle des quarante mille nombres peut être digne de confiance. Cette conversation a lieu dans chaque usine, chaque semaine, et c'est la raison pour laquelle un data scientist qui rejoint un fabricant dure environ un an. Les données sont là. Elles ne signifient tout simplement rien, et la personne qui sait ce qu'elles signifient est celle qui est sur le point de prendre sa retraite.

## La livre et le newton

Le matin du 23 septembre 1999, un engin spatial appelé Mars Climate Orbiter est arrivé sur Mars après neuf mois de vol et n'est pas passé au-dessus de l'atmosphère comme prévu. Il y est entré. La mission a été perdue, et le coût a été de cent vingt-cinq millions de dollars.

La cause, lorsqu'elle a été trouvée, était une unité. Les données de propulseur qu'un sous-traitant a fournies à l'équipe de navigation étaient en livres-force seconde. Le logiciel de navigation qui les consommait s'attendait à des newton-seconde. Les deux nombres diffèrent d'un facteur d'environ quatre et demi, et l'erreur, appliquée à chaque petite mise à feu de propulseur sur neuf mois de croisement, s'est accumulée en une trajectoire qui était assez déviée pour détruire l'engin spatial. Ce n'était pas une défaillance de la physique, ni de l'ingénierie, ni de la compétence de quiconque dans son propre domaine. C'était une défaillance à la frontière entre deux domaines qui avaient chacun fait leur travail correctement et ne s'étaient pas mis d'accord sur ce qu'un nombre signifiait.

J'ai pensé à cette mission plus qu'à tout autre événement dans l'histoire du logiciel, parce que la version industrielle de cela se produit tous les jours, silencieusement, dans un tableur que personne ne possède.

La verrerie achète du calcin à la tonne et le four est chargé en kilogrammes, et la conversion est de 1 000, et elle est correcte, et elle est écrite à trois endroits. La ligne de mise en bouteille mesure le sirop en litres par heure et la recette est en grammes par litre, et la densité est une fonction de la température, et la fonction est dans un classeur. Le fournisseur d'un constructeur de machines cite un poids de fonte en kilogrammes et le design est en millimètres et la densité de la fonte est de 7,2 grammes par centimètre cube, et la personne qui le sait est celle qui est là depuis le plus longtemps. Aucun de ces cas n'est un désastre. Chacun d'eux est un endroit où un nombre peut être erroné d'un facteur, et le facteur est invisible, parce que le nombre ressemble à un nombre.

L'orbiteur de Mars est la version de cela qui a fait les journaux. La version d'usine est un lot de 2 400 kilogrammes qui a été chargé avec 2 400 livres, ce qui est un lot de 1 089 kilogrammes, et le réacteur n'a pas débordé, et le rendement était faible, et l'enquête a pris trois semaines et s'est terminée par une note dans une procédure. Voilà le coût ordinaire d'une unité manquante : pas un engin spatial, juste un mauvais mois.

## Quatre protocoles et un espace de noms

L'usine résout le problème du transport depuis quarante-cinq ans, et elle l'a bien résolu. Le problème qu'elle n'a pas résolu est le problème du sens, et la différence entre les deux est la différence entre un service postal et un carnet d'adresses.

Modbus est apparu en 1979, de Modicon, et c'est la raison pour laquelle une machine de 1985 peut encore être lue par un système de 2026. C'est un protocole d'une économie étonnante : un numéro de registre, un code de fonction, une valeur, une somme de contrôle. Il n'a aucun concept de nom de balise, d'unité ou d'horodatage. Il a un nombre et une adresse, et tout le reste est une convention sur laquelle deux ingénieurs se sont mis d'accord une fois, dans une pièce, et ont écrite dans un document qui est maintenant dans un tiroir.

OPC est apparu en 1996 et a mis un nom sur le registre. Il était construit sur les technologies Windows de l'époque, et il a fait pour les années 1990 ce que Modbus avait fait pour les années 1980 : il a rendu les données accessibles à des logiciels qui n'étaient pas le logiciel propre de la machine. Puis, en 2006, OPC UA est arrivé, standardisé plus tard sous le nom IEC 62541, et il a fait trois choses à la fois. Il a déplacé le protocole hors de Windows. Il a ajouté la sécurité, de sorte qu'un client puisse s'authentifier et qu'un message puisse être chiffré. Et il a ajouté un modèle d'information, qui est la partie qui importe ici : OPC UA ne transporte pas seulement une valeur, il transporte le type de la chose à laquelle la valeur appartient, et le type peut avoir une structure, et la structure peut dire que ceci est une température en degrés Celsius appartenant à une zone d'un four.

MQTT est arrivé en 1999, d'un problème dans les oléoducs, et c'est un protocole de publication et d'abonnement : un appareil publie sur un sujet, et quiconque s'est abonné à ce sujet le reçoit. Il est léger, il survit aux mauvais réseaux, et c'est la raison pour laquelle un capteur avec une batterie peut rapporter pendant un an. Par-dessus, la Fondation Eclipse a publié une spécification appelée Sparkplug, qui ajoute un modèle d'état et une structure de sujet, de sorte qu'un abonné peut savoir non seulement qu'une valeur est arrivée mais si l'appareil qui l'a envoyée est en ligne, et quel type d'appareil c'est.

Quatre protocoles, quatre époques, et une usine aura les quatre en marche en même temps, parce que les machines durent trente ans et les protocoles non. Ce n'est pas un problème à résoudre ; c'est une condition à gérer. L'outil de gestion est une convention de nommage, et l'industrie s'est fixé un nom pour cela : l'espace de noms unifié.

L'idée est assez simple pour être énoncée en une phrase et assez difficile à réaliser pour que la plupart des usines ne la terminent jamais. Chaque actif obtient un chemin. Chaque signal obtient un nom à l'intérieur de ce chemin. Le chemin est construit à partir de la hiérarchie propre de l'usine --- site, zone, ligne, machine, composant --- et il est le même chemin dans l'automate, dans la passerelle, dans l'historien et dans l'agent. Il y a un seul nom pour la température de sortie du pasteurisateur, et c'est le même nom dans le tableau de bord, le registre de lot et la requête que l'agent écrit à trois heures du matin.

La raison pour laquelle cela est difficile n'est pas technique. C'est que la convention de nommage oblige l'usine à décider ce que sont ses actifs. Le pasteurisateur est-il un seul actif ou quatre ? La deuxième tête de remplissage est-elle un composant de la remplisseuse ou un actif en soi ? La réponse dépend de ce que vous voulez demander, et ce que vous voulez demander dépend de ce que vous voulez décider, ce qui nous ramène à l'inventaire des décisions et aux neuf décisions qui portent l'argent.

![Diagram](../../assets/diagrams/d09-data-path.FR.svg)

## Trois couches de sens

Ainsi, la forme des données a trois couches, et une usine qui n'a que la première est une usine avec un historien et sans mémoire.

La première couche est le signal : un nombre, à un moment, provenant d'un canal. C'est ce que Modbus vous donne, et c'est ce que l'historien stocke, et c'est nécessaire et insuffisant.

La deuxième couche est la balise : un nom, une unité, un type, une plage. C'est ce qu'OPC UA vous donne, et c'est ce que l'espace de noms unifié organise. Une balise est une promesse que le nombre signifie quelque chose de spécifique : ceci est une température, en degrés Celsius, de la sortie du pasteurisateur, et elle est censée être comprise entre 72 et 78, et si elle est de 400, le transmetteur est cassé plutôt que le lait.

La troisième couche est la relation : cette balise appartient à cet actif, cet actif exécutait cet ordre, cet ordre appartient à ce client, ce lot a consommé ce lot de calcin de ce fournisseur. C'est la couche qu'une hiérarchie ne peut pas contenir, parce qu'une hiérarchie est un arbre et que le monde est un graphe. Le pasteurisateur appartient à la ligne, et la ligne appartient au site, et c'est un arbre. Mais le lot qui a tourné sur la ligne mardi a consommé du matériel provenant de trois lots, dont l'un a également été utilisé sur une autre ligne lundi, et c'est un graphe, et aucune quantité d'indentation ne fera de cela un arbre.

C'est ce que les gens veulent dire quand ils disent graphe de connaissances, et l'expression a été ruinée par des vendeurs qui l'utilisent pour signifier une base de données avec un logo différent. La définition utile est modeste : un ensemble d'objets et un ensemble de relations nommées entre eux, interrogeable dans les deux sens. Quels lots ont utilisé du calcin de ce fournisseur ? Quelles machines ont touché ce lot ? Quels clients ont reçu un produit fabriqué lors de l'équipe de nuit du 14 mars ? Une hiérarchie répond à la première question seulement si vous savez déjà où chercher. Un graphe y répond parce que la relation est une chose qui existe, avec un nom, et peut être parcourue des deux extrémités.

L'agent a besoin des trois couches, et il en a besoin pour une raison facile à manquer. Il n'en a pas besoin pour dessiner un graphique. Il en a besoin pour faire une inférence qu'un humain fait sans s'en rendre compte. Lorsque le four dérive et que le ratio de calcin est élevé, une personne dans l'usine pense : le calcin venait du lot qui a été broyé lundi, et le calcin du lundi avait plus de vert, et le calcin vert change le comportement de fusion. Cette chaîne a quatre maillons, et chaque maillon est une relation, et l'agent ne peut la suivre que si les relations sont écrites. Si elles ne le sont pas, l'agent a une température et un nombre et aucun moyen de les joindre, et il fera ce que le MES a fait : lever une alarme et attendre.

Il y a une quatrième chose dans la forme, et c'est le temps. Un échantillon est une valeur à un instant. Un événement est un changement d'état avec un début et une fin : la machine s'est arrêtée à 03:12 et a démarré à 03:21. La plupart des usines stockent des échantillons et dérivent des événements, et la dérivation est là où se produisent les disputes, parce qu'un arrêt de neuf minutes et un arrêt de neuf minutes et une seconde sont le même arrêt pour une personne et deux enregistrements différents pour un rapport. L'agent a besoin de l'événement, parce que l'événement est ce dont une décision parle, et l'événement doit être stocké avec sa raison et pas seulement sa durée.

La dernière pièce de la forme est celle qui transforme les données en un enseignant. Dans une usine qui fabrique le même produit correctement, certains lots sont meilleurs que d'autres, et la différence n'est pas un mystère : c'est un ensemble de conditions qui étaient présentes et n'ont pas été enregistrées comme importantes. L'industrie appelle le meilleur d'entre eux le lot doré, un terme qui vient de la fermentation et s'est répandu à tout. Un lot doré est un exemple étiqueté, et un exemple étiqueté est ce dont un modèle a besoin. L'usine en génère depuis des années, dans l'historien, sans étiquette, à côté de deux cent cinquante millions de zéros.

## L'objection concernant les quarante mille balises

L'objection est celle que j'entends de chaque responsable informatique qui est déjà passé par là, et elle est tout à fait raisonnable.

*La sémantique est un luxe. Nous avons quarante mille balises, six mille d'entre elles sont actives, et aucun budget pour les nommer. Vous nous demandez de passer deux ans sur un projet de nommage avant d'obtenir une seule décision. Et le graphe de connaissances est un diagramme de vendeur qui devient une base de données que personne n'interroge.*

Les deux moitiés ont raison, et les deux moitiés ont une réponse qui n'est pas « faites-le quand même ».

La première réponse est que vous ne nommez pas quarante mille balises. Vous nommez les actifs, puis vous nommez les signaux dont dépend l'inventaire des décisions. À Acque Alpina, l'inventaire a donné trente-trois décisions, et les signaux dont ces décisions ont besoin sont venus à environ quatre cents. Quatre cents balises avec une unité, une plage et une relation représentent un mois de travail pour deux personnes, pas deux ans. Les cinq mille six cents autres peuvent rester dans l'espace de noms avec un nom généré et aucune signification déclarée, et c'est honnête : elles sont disponibles pour une question future et personne n'a encore prétendu qu'elles signifient quoi que ce soit.

La deuxième réponse est que le graphe doit gagner sa place en répondant à une question que la hiérarchie ne peut pas. À la verrerie, la question était : quels lots au cours des quatre-vingt-dix derniers jours ont utilisé du calcin du fournisseur dont le matériau a changé en mars ? Cette question n'a pas de réponse dans un arbre, et elle a pris onze minutes à répondre dans un graphe, et la réponse a changé une décision d'achat. Si une usine ne peut pas nommer une question comme celle-ci, elle ne devrait pas construire un graphe. Elle devrait construire l'espace de noms et s'arrêter, et l'argent qu'elle économise est réel.

Il y a une troisième réponse, et c'est celle sur laquelle j'insisterais. La forme des données n'est pas un projet avec une fin. C'est une habitude que l'usine garde, comme elle garde un calendrier d'étalonnage. Chaque nouvelle machine ajoute des balises. Chaque nouveau client ajoute une relation. Si personne ne possède la forme, elle se dégrade, et dans cinq ans l'usine aura un second `AI_1047`, et ce sera un autre transmetteur, et les zéros seront nouveaux.

## Ce dont l'agent a besoin

Je veux conclure par ce que l'agent fait réellement avec tout cela, parce que la forme est facile à confondre avec une préférence esthétique.

À trois heures du matin, à la verrerie, l'agent voit une dérive sur la zone quatre du four. Il a une température, qui est un signal. Il a une zone, qui est une balise avec une unité et une plage. Il a le lot qui a été chargé une demi-heure plus tôt, le ratio de calcin de ce lot, le fournisseur de ce calcin, l'ordre qui est en cours, le client qui attend, et les quatre dernières fois que cela s'est produit, avec ce qui a été fait et ce que cela a coûté. Ce sont des relations, et c'est la différence entre une alarme et une décision.

Rien de tout cela n'est possible si le lot est une chaîne de caractères dans un champ de commentaire, si le fournisseur de calcin est un nom dans un bon de commande qui n'a jamais été joint au lot, et si la zone s'appelle `AI_1047`. L'agent n'est pas magique. C'est un raisonneur avec une mémoire, et un raisonneur sans forme est une machine qui produit des phrases confiantes sur rien.

À Acque Alpina, avant de quitter l'atelier, Irene a demandé au technicien de maintenance de planifier le téléchargement qui supprimerait `AI_1047` du programme. Il a dit qu'il le ferait, lors de l'arrêt estival. Puis il a dit quelque chose de mieux : « Mais nous devrions vérifier combien d'autres sont comme ça. »

Ils ont vérifié. Il y en avait soixante et un. C'est le nombre que je mettrais sur la première page de tout projet de données : pas quarante mille balises, pas huit ans d'historique, mais soixante et un canaux qui écrivent un nombre que personne n'a regardé depuis 2018. L'usine n'a pas besoin d'un plus grand lac. Elle a besoin d'un plus petit mensonge.

Maintenant, l'agent peut voir l'usine, et l'usine peut être interrogée dans ses propres mots. La prochaine question est ce que l'agent surveille, et à quelle fréquence il décide, et ce qu'il fait à trois heures du matin quand personne n'est éveillé pour être consulté.
