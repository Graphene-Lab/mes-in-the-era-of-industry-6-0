# Chapitre 24 --- Le Jumeau et le Et-si

L'ordinateur portable est posé sur le coin du bureau, dans la boîte vitrée, et pendant onze minutes personne ne dit rien.

Il est quatorze heures vingt un mardi d'octobre, et la lumière extérieure est le blanc plat d'un après-midi nuageux. La ligne tourne à 1 940 par heure, un numéro que personne dans la pièce ne regarde. Le ventilateur de l'armoire à dossiers tourne. L'imprimante clique une fois, sans raison, comme le font les imprimantes.

Sur l'écran, il y a un nuage de cinq cents points.

Chiara Ferrero tient sa tasse et l'a oubliée. Elia Gatti se tient dos à la fenêtre, parce qu'il ne s'assoit pas dans ce bureau, et rester debout lui permet de surveiller la ligne par-dessus l'écran. Je suis à la porte, mon manteau sur le bras, c'est là que j'ai appris à me tenir dans les usines, parce qu'un visiteur qui s'assoit change la réunion.

Les points sont la réponse à une question arrivée par e-mail le lundi et qui, dans une usine ordinaire, aurait reçu une réponse lors d'une réunion le jeudi et d'un essai le vendredi. Une chaîne de magasins d'articles ménagers basée à Bologne veut quarante mille verres dans une nouvelle taille, vingt-quatre centilitres au lieu de trente, en ambre au lieu de transparent, livrés dans trois semaines. Le directeur commercial a déjà dit oui. C'est ce que font les directeurs commerciaux. La question est de savoir si l'usine le peut, et l'usine a été priée d'y répondre en un jour.

Le modèle qui y répond n'a pas été acheté. Il a été assemblé, sur huit mois, à partir de choses que l'usine possédait déjà : la liste des actifs du système de maintenance, l'itinéraire et le temps de cycle de chaque article du MES, la courbe de recuit du lehr du fichier de mise en service, l'inventaire des moules, le schéma des équipes, le ratio de calcin de chaque lot pendant six ans, et le tarif de l'électricité. C'est un modèle de Vetreria Bosco, pas une photographie de celle-ci. Il n'y a pas de verre dedans. Il a les temps, les températures, les capacités et les files d'attente, et il est alimenté chaque nuit avec ce que l'usine a réellement fait, de sorte qu'un matin donné, son idée de l'usine a un jour de retard au lieu d'un an.

Onze minutes, c'est long dans une pièce avec un ventilateur.

Les points se résolvent. Chaque point est l'un des cinq cents futurs, et les axes sont la date de livraison en bas et le coût de la semaine sur le côté. La plupart des points sont dans un nœud serré à gauche. Une queue d'entre eux s'écarte vers la droite, vers la fin du mois, et quelques attardés dépassent le haut du graphique là où le coût cesse d'être un nombre et devient une conversation.

« Alors, » dit Ferrero, « pouvons-nous ? »

« La plupart du temps, » dit l'ingénieur qui l'a construit, qui s'appelle Tommaso Rea et qui est dans l'usine depuis juin. « Quatre cent douze des cinq cents finissent à temps. Dans les quatre-vingt-huit autres, il faut que quelque chose cède. »

« Quoi cède ? »

« Le lehr. Dans soixante-dix-neuf des quatre-vingt-huit, c'est le lehr. »

Et voilà, en une phrase, la chose que la réunion du jeudi aurait trouvée vendredi après-midi avec trois mille verres déjà dans le tas de calcin. La nouvelle taille n'est pas un problème pour le four, qui se moque de la forme dans laquelle la goutte est soufflée. C'est un problème pour le tunnel de recuit, parce qu'un verre de vingt-quatre centilitres a une base plus épaisse qu'un trente, pour la simple raison qu'un verre plus petit a besoin de plus de poids en bas pour tenir debout, et une base plus épaisse doit être refroidie plus lentement, sinon elle porte une contrainte qui apparaît sous forme de fissure trois jours plus tard dans un entrepôt à Bologne. Ralentir le tapis pour le recuire correctement et le plafond du lehr tombe de deux mille par heure à environ 1 860. Pas une catastrophe. Une taxe de sept pour cent sur chaque heure où l'article tourne.

La deuxième chose que le modèle a trouvée est celle dont personne n'avait parlé. La partie coûteuse de la commande n'est pas la taille. C'est la couleur. Passer du transparent à l'ambre n'est pas un changement de moule de quatre-vingt-dix minutes ; c'est cinq heures de purge du bassin de travail, parce que la couleur vit dans le réfractaire et dans le verre qui s'y trouve, et elle ressort lentement, en dégradé, pendant les quatre premières heures de la nouvelle série. Cinq heures à deux mille par heure, c'est dix mille verres de verre de transition qui seront vendus comme secondes ou refondus. Le client paie quarante mille verres et l'usine en fera cinquante mille pour les livrer.

Le modèle a mis les deux faits au même endroit, ce qui est la seule chose qu'on ait jamais demandé à un modèle de faire et celle à laquelle les réunions sont les plus mauvaises.

## Le Modèle et le Miroir

La simulation n'est pas nouvelle. À Houston, en avril 1970, lorsqu'un réservoir d'oxygène a explosé sur Apollo 13 et a transformé un alunissage en sauvetage, les procédures qui ont ramené l'équipage chez lui ont été écrites au sol et répétées dans les simulateurs avant d'être lues à l'équipage. L'épurateur de dioxyde de carbone qui devait être construit avec un tuyau de combinaison et un sac en plastique a été construit d'abord dans un simulateur, par des hommes ayant les mêmes matériaux devant eux, puis décrit, étape par étape, par radio. La poussée qui a fait contourner la face cachée de la lune au vaisseau a été exécutée dans le simulateur jusqu'à ce que les chiffres cessent de bouger. Personne ne l'a volée d'abord. C'est à quoi sert une simulation : c'est un endroit où se tromper sans frais.

Ce qui est nouveau, ce n'est pas l'idée d'un modèle. C'est la plomberie.

En 2002, Michael Grieves, un ingénieur travaillant sur la gestion du cycle de vie des produits, a décrit ce qu'il appelait un espace miroir : une représentation virtuelle d'un produit physique, liée à lui, mise à jour par lui, et utilisée pour le comprendre. L'idée est restée dans le monde du PLM pendant la majeure partie d'une décennie, puis la NASA l'a reprise dans ses feuilles de route technologiques vers 2010, où l'expression *jumeau numérique* apparaît dans le contexte de vaisseaux spatiaux trop éloignés pour être inspectés. Un jumeau n'est pas une simulation que l'on exécute une fois à l'étape de la conception. C'est un modèle qui est maintenu vrai par la chose qu'il modélise, en continu, aussi longtemps que la chose existe.

![Diagramme](../../assets/diagrams/d20-twin-loop.FR.svg)


La différence compte plus qu'il n'y paraît. Une simulation répond à une question sur une usine qui a été conçue. Un jumeau répond à une question sur une usine qui fonctionne. La simulation est étalonnée à la mise en service et devient lentement une fiction, parce que l'usine change et que le modèle ne change pas : une pompe est remplacée avec une courbe différente, un convoyeur est raccourci, un jeu de moules est retiré, un nouvel article est introduit avec un temps de cycle que personne n'a saisi. Le jumeau est alimenté, donc il dérive pendant un jour puis revient. Sa précision n'est pas une propriété du modèle. C'est une propriété de la boucle.

À Vetreria Bosco, la boucle tourne la nuit, quand l'usine est calme et que l'historien peut être lu sans concurrencer la ligne. Le modèle ingère ce que l'usine a fait, le compare avec ce que le modèle a prédit, et là où les deux ne sont pas d'accord, il ne s'ajuste pas silencieusement. Il signale le désaccord, parce qu'un désaccord entre une usine et son jumeau est une information : soit l'usine a changé et personne ne l'a dit au modèle, soit le modèle a tort sur l'usine, et ces deux choses sont des choses qu'un directeur d'usine veut savoir avant qu'un client ne demande quarante mille verres ambre.

Cette réconciliation nocturne est la partie la moins glamour de tout l'appareil, et c'est la partie qui décide si le jumeau vaut la peine d'être possédé. Un modèle qui est autorisé à dériver vers ce que l'usine a fait hier sera d'accord avec l'usine et ne lui dira rien. Un modèle qui est corrigé à la main, une fois par trimestre, par un ingénieur qui a d'autre travail, aura raison sur le dernier trimestre. Le jumeau doit être corrigé par les données et audité par une personne, dans cet ordre, sinon il devient un document de plus qui décrit une usine qui n'existe plus.

## Une Distribution, Pas un Nombre

La deuxième chose à comprendre sur la réponse est sa forme.

Une personne à qui l'on demande si l'usine peut exécuter la commande vous donnera un nombre, parce qu'une personne est interrogée pour un engagement et un engagement est un point. Oui, nous pouvons, pour le vingt-huit. Le modèle vous donne une distribution, parce que le modèle n'est pas interrogé pour un engagement ; il est interrogé sur ce qui arriverait, et ce qui arriverait dépend de choses qui ne sont pas encore décidées : si le transformateur de calcin livre mardi ou mercredi, si la ceinture du lehr maintient sa vitesse, si la série ambre commence à dix-huit heures ou à vingt-deux heures, si le client accepte une livraison partielle.

Alors la réponse est cinq cents exécutions, et les exécutions diffèrent dans les valeurs des choses qui ne sont pas encore connues, et la sortie est une forme.

Ferrero regarde la queue et pose la question qu'un directeur d'usine pose, qui n'est pas « quelle est la moyenne » mais « quel est le pire cas qui n'est pas un désastre. »

« Quatre-vingt-huit sur cinq cents, soit dix-sept pour cent. À quoi ressemble une mauvaise exécution ? »

« Un à trois jours de retard, sur environ soixante d'entre elles. Le reste est pire : quatre jours ou plus, et dans onze de celles-ci, vous perdez la commande entièrement, parce que la chaîne a une promotion le cinq novembre et une livraison après cela ne vaut rien pour eux. »

« Et la cause dans les mauvaises ? »

« La même cause à chaque fois. Le lehr. Le modèle ne peut pas trouver une exécution où le lehr va bien et où la commande est en retard. »

C'est le moment où le jumeau gagne sa place dans la pièce, et ce n'est pas parce qu'il est intelligent. C'est parce qu'il convertit une dispute d'opinions en une question sur un mécanisme. Le directeur commercial croit que l'usine peut le faire parce que l'usine a fait des choses plus difficiles. Le planificateur de production croit que non parce que le planificateur se souvient de septembre. Aucun des deux ne sait que dans cette commande particulière, la contrainte contraignante a basculé du four, où l'usine a passé vingt ans à construire son intuition, vers un tunnel dont personne n'a pensé depuis qu'il a été installé.

Gatti, qui n'a rien dit depuis quinze minutes, pose la question pratique.

« Et si nous faisions tourner l'ambre la nuit et gardions le transparent en petite taille le jour ? Deux articles, un lehr. »

L'ingénieur tape. Les points se réorganisent. Quatre cent soixante et un finissent à temps. La queue se réduit de moitié. Et un nouveau coût apparaît dans le modèle qui n'était pas là avant : deux changements supplémentaires dans la semaine, chacun de quatre-vingt-dix minutes, chacun de trois mille verres de production perdue, et un jeu de moules qui doit être porté à température deux fois au lieu d'une.

« Voilà, » dit Gatti. « C'est celui que j'aurais manqué. Je l'aurais fait tourner la nuit et j'aurais cru être malin, et puis j'aurais perdu jeudi à cause des moules. »

Le modèle ne lui a pas dit qu'il avait tort. Il lui a montré le prix d'avoir raison, ce qui est un service différent et plus utile.

## Le Lot d'Or et le Météo

Il y a un lot dans l'histoire de l'usine dont tout le monde se souvient et que personne ne peut reproduire, et il vaut une section à part parce que c'est là que le jumeau cesse d'être un outil de planification et devient quelque chose de plus proche d'un souvenir.

En février 2019, l'usine a fait tourner un lot, B-1874, qui est sorti avec un taux de rebut de 1,1 pour cent contre une norme de 2,4. Ce n'était pas un petit lot et ce n'était pas un lot chanceux ; il a tourné pendant trois jours et le chiffre a tenu. Le contremaître de l'époque a écrit dans le livre de quart que le verre « coulait comme de l'huile », ce genre de phrase qu'une usine garde pendant trente ans et ne peut pas utiliser.

L'agent a été chargé, à l'automne, de découvrir ce qui était différent. Il a parcouru le lot à travers le graphe de tout ce qui avait été enregistré à son sujet : le ratio de calcin, qui était de 36,5 pour cent et inférieur à ce que l'usine fait habituellement ; le taux de tirage, qui était à 98 pour cent pendant les trois jours ; le point de consigne de la zone quatre, qui était de 1 562 degrés et onze degrés en dessous de là où il se trouve maintenant ; l'humidité du lot, qui était de 0,4 pour cent parce que le sable était arrivé sec ; l'humidité ambiante dans la maison du lot, qui était de 31 pour cent parce que c'était février et que les fuites du toit étaient gelées ; et le fournisseur de cendre de soude, qui était une entreprise en Toscane qui a fermé en 2021.

Six conditions. Quatre d'entre elles sont des décisions que l'usine peut prendre lundi matin : le ratio de calcin, le taux de tirage, le point de consigne et l'humidité du lot, qui est une question de combien de temps le sable reste dans le séchoir. Deux d'entre elles ne le sont pas : la météo en février, et un fournisseur qui n'existe plus.

La réponse de l'agent n'était pas « refaire le lot B-1874. » C'était un tableau avec six rangées et une colonne qui disait, pour chacune, si l'usine pouvait la reproduire, et à quel coût. Cette réponse vaut plus que le lot, parce qu'elle dit à l'usine que soixante-dix pour cent de sa meilleure semaine était une décision et trente pour cent de la chance, et elle met fin à l'argument qui dure depuis 2019 sur le fait de savoir si le livre de quart avait raison.

La tentation, et elle est forte, est de prendre les quatre conditions reproductibles et d'en faire une règle : faire tourner chaque lot à 36,5 de calcin et 1 562 dans la zone quatre. Le modèle vous laissera le faire, et le modèle vous montrera ce que cela coûte, parce que le ratio de calcin n'est pas gratuit : moins de calcin signifie plus de matière première, et la matière première est le deuxième plus gros coût de l'usine après l'énergie. Le lot d'or est un professeur, pas une recette. Ce qu'il enseigne, c'est quelles de vos variables comptent vraiment, et la réponse n'est généralement pas celle dont l'usine discute.

## La Salle de Formation

À seize heures quarante, le même modèle fait un travail différent dans une pièce à côté du magasin de moules, et le travail est moins cher et plus difficile à contester.

La pièce a un casque sur une table, deux manettes, un écran, et une chaise boulonnée au sol pour qu'un homme portant un casque ne marche pas dans un mur. Nadir El Amrani a vingt-quatre ans et est à l'usine depuis cinq semaines, et il apprend à changer le thermocouple dans le bassin de travail, un travail effectué à l'extrémité chaude, sur une machine à mille cinq cents degrés, dans un espace où une erreur coûte soit une brûlure, soit une semaine de mauvais verre.

La procédure prend environ quarante minutes sur le vrai four. Dans le casque, elle en prend vingt, et elle peut être mal faite quatre fois sans que personne ne soit blessé. Le modèle ne lui montre pas une vidéo de la procédure. Il lui montre le bassin de travail, à la température qu'il a réellement, avec le bouclier là où il se trouve réellement, et il lui permet d'atteindre la mauvaise clé et de découvrir que la mauvaise clé ne convient pas, et il place la valeur de couple à côté du boulon dans l'air là où son œil se trouve déjà.

Rossi regarde la quatrième exécution depuis la porte, les bras croisés, et ensuite il dit la seule chose qui compte.

« Il l'a fait dans le bon ordre. L'ordre est la chose. Le couple, il l'apprendra. »

Voilà tout l'argument pour s'entraîner sur un jumeau plutôt que sur une machine, et ce n'est pas une question de coût, bien que le coût soit réel : une heure de temps de four pour l'entraînement est une heure de la vie de l'usine, et une séance d'entraînement sur le vrai bassin de travail ne peut pas être programmée quand la ligne fabrique de l'ambre pour Bologne. C'est une question de droit à se tromper. Un nouveau technicien sur un vrai bassin de travail a une seule tentative et la main d'un superviseur sur son poignet. Dans le modèle, il a quatre tentatives, et la cinquième est celle qui compte.

La même pièce, le même modèle, trois utilisations dans un après-midi : une question sur le mois prochain, une question sur 2019, et une question sur un homme qui est ici depuis cinq semaines. Un jumeau n'est pas un écran qui montre l'usine. C'est l'usine, sous une forme à laquelle on peut poser des questions, et le fait de poser des questions est la seule chose qui le distingue d'un dessin très coûteux.

## L'Objection

L'objection arrive, comme elle le fait habituellement, de la personne qui a le plus à perdre, et elle n'est pas stupide.

« Nous avons fait cela en 2005, » dit Aldo Bosco. Il a soixante et onze ans et il vient encore le mardi. « Une entreprise de Milan nous a construit un modèle du four. Il a coûté cent quarante mille euros et il était faux en un an, et nous l'avons utilisé deux fois. »

Il a raison sur le modèle, et la raison pour laquelle il était faux est la raison pour laquelle celui-ci pourrait l'être : un modèle qui n'est pas alimenté devient un document. En 2005, le modèle du four a été étalonné sur trois semaines de données prises à la main, puis l'usine a remplacé un thermocouple, changé deux fois de fournisseur de calcin, et reconstruit l'extrémité de travail, et le modèle a continué à prédire un four qui avait cessé d'exister. Ce n'était pas un mauvais modèle. C'était un modèle non entretenu, et un modèle non entretenu est pire que pas de modèle, parce qu'il est cité dans les réunions.

La seconde moitié de l'objection concerne l'argent, et elle est plus juste qu'elle n'en a l'air. Un jumeau n'est pas gratuit. Le modèle de Vetreria Bosco a coûté environ 90 000 € à construire, la plupart dans les huit mois du temps d'un ingénieur, et il coûte environ 14 000 € par an pour être alimenté et audité. Pour une usine avec un chiffre d'affaires de dix millions, c'est un vrai chiffre, et il doit être défendu.

La défense n'est pas les onze minutes. Onze minutes est une belle chose à regarder, et aucune usine n'a jamais payé pour une belle chose à regarder. La défense est le nombre de questions que l'usine pose avec un essai parce qu'elle n'a pas d'autre moyen d'y répondre. À Vetreria Bosco, c'était, avant le jumeau, environ trente par an : un nouvel article, un nouveau moule, un client qui veut un emballage différent, un changement dans le mélange de calcin. Chaque essai coûte deux changements et un jour de temps de ligne, soit 2 520 € de production perdue avant même de compter le rebut de l'essai lui-même, et chacun est fait sur la vraie ligne, au vrai rythme, avec de vrais clients qui attendent. Trente de ceux-ci par an, c'est 75 000 € de temps de ligne passés à apprendre des choses qu'un modèle aurait pu vous dire en onze minutes, et cela avant l'essai qui tourne mal.

La réponse plus profonde concerne ce que sait une usine. Demandez à un directeur d'usine quelle est la contrainte et elle vous le dira, et elle aura raison sur la contrainte contre laquelle elle se bat depuis deux ans et tort sur celle qui a bougé le mois dernier. Ce n'est pas un manque d'attention. C'est ce qu'est une usine : un système de dix mille variables dans lequel la contrainte contraignante bouge, et la connaissance de l'endroit où elle a bougé vit chez les gens qui sont sur le sol à l'heure où elle bouge. Un jumeau est un moyen de poser à l'usine une question à laquelle elle ne peut pas répondre de mémoire, et la réponse n'est aussi bonne que la volonté de l'usine de garder le modèle honnête.

## Onze Minutes

La commande a été acceptée, le jeudi, avec une condition que le client n'a pas vue et n'avait pas besoin de voir : la série ambre commencerait dans la nuit du vingt-quatre, la commande transparente pour le fournisseur d'hôtels à Vérone serait déplacée de deux jours vers la droite, et le ratio de calcin serait maintenu à 39 pour la semaine, ce qui était le nombre que Rossi et l'agent avaient convenu en mai après la dérive de la zone quatre.

La semaine a tourné à 1 930 par heure, soit 96,5 pour cent d'un taux que l'usine ne peut pas dépasser, et elle a expédié le vingt-huit, et le rebut sur le nouvel article était de 2,6 pour cent contre un prédit de 2,4. La prédiction était fausse de deux dixièmes de point, et le modèle l'a dit dans son rapport nocturne, et l'ingénieur a passé une matinée à découvrir pourquoi : le jeu de moules pour le vingt-quatre centilitres avait été retravaillé en 2021 et ses canaux de refroidissement étaient quatre pour cent plus étroits que le dessin. Personne n'avait mis à jour le registre des actifs. Le modèle a été corrigé, et le prochain article qui a utilisé ce jeu de moules a été prédit correctement.

C'est ce que les onze minutes ont réellement acheté : non pas la réponse à une question, mais la correction d'un enregistrement, qui sera juste pour les cinq prochaines années.

Un jumeau n'est pas une boule de cristal, et la tentation de le traiter comme tel est la principale façon dont ces projets échouent. Il ne vous dit pas ce qui arrivera. Il vous dit ce qui arriverait sous des hypothèses que vous pouvez inspecter, et il vous montre lesquelles de ces hypothèses la réponse est sensible, et il vous dit quand il a cessé d'être vrai. Une usine qui l'utilise pour éviter un essai l'utilise bien. Une usine qui l'utilise pour éviter une décision l'a mal compris, parce que le modèle exécutera volontiers mille futurs dans lesquels personne n'a à appeler le client.

Ce que le jumeau ne peut pas faire, c'est vous dire pourquoi le lehr est la contrainte. Il connaît la courbe de recuit, la vitesse du tapis et l'épaisseur de la base. Il ne sait pas que la courbe a été fixée en 2011 par un homme qui a pris sa retraite, qu'il l'a fixée de manière conservatrice à cause d'un problème de fissuration en 2009 qui s'est avéré être un agent de démoulage, et que l'usine paie une taxe de sept pour cent sur les petits articles depuis lors pour une raison qui n'existe plus. Cette connaissance n'est pas dans le modèle et pas dans le MES. Elle est dans les relations entre une date, une personne, une décision et un défaut, et la seule structure qui détient des relations de ce genre est un graphe.

Le jumeau répond au « et si ». Le graphe répond au « pourquoi ».

C'est là que nous allons ensuite.
