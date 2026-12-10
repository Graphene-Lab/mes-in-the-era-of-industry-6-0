# Chapitre 20 --- La carrière au bout de la route

La carrière est encore dans l'ombre à 5 h 50 du matin, et la seule chose qui bouge est l'eau.

Elle descend le banc dans un tuyau en plastique noir, se divise à un collecteur, et tombe sur la coupe en deux nappes minces qui blanchissent là où elles frappent la pierre. La scie à fil est une boucle d'acier avec des perles de diamant enfilées comme un chapelet, courant entre deux volants d'inertie distants de quarante mètres, et elle émet un bruit qui n'est pas un bruit de coupe : un bourdonnement grave et régulier, le bruit d'une machine qui fait quelque chose lentement et correctement. L'eau emporte la poussière sous forme de boue grise que les hommes appellent marmettola, et la boue coule dans le chenal qu'ils ont creusé dans le sol du banc et dans un bassin de décantation, et à six heures le bassin a la couleur du lait.

Giulio Fanti est le responsable du site, et il est sur cette montagne depuis vingt-six ans. Il arpente le banc chaque matin avant que le soleil ne passe par-dessus la crête, et il l'arpente comme un homme arpente un toit qu'il a réparé : sans regarder la vue, en regardant les bords. Il y a quatre scies sur trois bancs. Deux coupent, une est en cours de déplacement, et une, sur le banc supérieur, est inactive depuis mardi parce que le bloc qu'elle coupait s'est avéré avoir une ligne de fracture et que le client ne le voulait pas.

Le bloc sous la scie ce matin mesure 6,4 mètres de long, 3,2 de large et un peu plus de 3 de haut, et c'est celui destiné au studio de Milan. Il porte un numéro à la craie sur sa face, une destination, et une valeur d'environ 28 000 €, ce que vaut un bloc de cette taille et de cette blancheur lorsqu'il sort de la montagne en une seule pièce et monte sur un camion sans fissure. La scie le coupe depuis dix-neuf heures. Il lui reste deux jours.

Nello Tosi est au panneau de commande, qui est un boîtier en inox sous un capot en plastique, et il surveille l'ampèremètre, la vitesse du fil et l'eau, dans cet ordre, parce que c'est l'ordre dans lequel ces trois choses tombent en panne. Il fait fonctionner des scies depuis onze ans, et il peut entendre une mauvaise coupe depuis la cabine d'un camion.

« L'eau est basse à gauche », dit-il quand Fanti arrive par la rampe.

« Ouvre la vanne d'un quart. »

« Je l'ai fait. C'est le filtre. »

Le filtre est un écran dans un boîtier de la taille d'un pot de peinture, et c'est le genre de pièce qu'on nettoie le vendredi, et aujourd'hui c'est mercredi. Tosi le nettoie quand même, et les nappes retrouvent leur pleine largeur, et le bourdonnement redevient ce qu'il était, et les deux hommes restent là une minute dans le bruit et l'humidité.

Voilà toute la matinée de la carrière : une machine qui coupe la pierre à quinze centimètres par heure, un homme qui l'écoute, et un filtre qui a besoin d'être nettoyé.

## Le banc et le bloc

L'extraction est la plus ancienne forme de production de ce livre et la moins indulgente, et il vaut la peine de dire clairement ce qui la différencie d'une usine.

Une usine décide de ce qu'elle va fabriquer. Une carrière décide de ce qu'elle peut fabriquer avec ce que la montagne lui donne. Le bloc n'est pas conçu ; il est trouvé. Il est découpé du banc en trois passes --- deux verticales, une horizontale en dessous --- et qu'il vaille 28 000 €, 4 000 € ou rien du tout est décidé par ce qu'il contient, ce que personne ne peut voir tant qu'il n'est pas sorti. Une fracture, une veine de fer qui rouillera et tachera, une poche d'argile : n'importe lequel de ces éléments transforme un bloc en tas de gravats dans la cour, et les gravats sont vendus à la tonne à une entreprise qui fabrique du carbonate de calcium, à un prix qui ne paie pas la coupe.

Alors la carrière fonctionne selon une étrange arithmétique. Elle est liée à ses actifs : quatre scies, trois bancs, une route. Elle est lente : une coupe prend deux jours, et la machine qui fait la coupe ne peut pas être pressée sans abîmer le fil et la pierre. Elle est lourde : le bloc qui sort du banc pèse vingt tonnes et est déplacé par une grue qui coûte plus cher par jour que la scie. Et elle est isolée : le site est à neuf kilomètres d'une route construite pour les camions, et au bout de cette route il n'y a ni fibre, ni câble, ni voisin.

L'isolement n'est pas un détail. C'est la raison pour laquelle ce chapitre existe. Une carrière est une usine au bout d'une route, et tout ce que l'usine moderne tient pour acquis --- un lien rapide vers un centre de données, une personne qui peut arriver en vingt minutes, un fournisseur à une heure de là --- est soit lent, soit coûteux, soit absent. La personne la plus proche capable de diagnostiquer un roulement est à Pise, à une heure en bas de la montagne, et l'entrepôt le plus proche qui stocke la pièce ferme à cinq heures.

C'est la condition dans laquelle les décisions ici doivent être prises, et cela façonne ce qu'un système peut être. Un système qui vit dans le cloud et a besoin d'un lien est un système qui est aveugle chaque fois qu'il pleut assez fort pour mettre l'antenne hors service, ce qui, sur cette montagne, arrive plusieurs fois par mois. Un système qui vit sur le banc et n'a besoin de rien est un système qui peut agir à 4 heures du matin pendant une tempête, et qui ne peut rien savoir de ce que le reste de l'entreprise sait.

Le compromis est celui vers lequel ce livre tend depuis le cloud privé : mettre la perception et les réflexes en périphérie, mettre la mémoire et le jugement dans le cloud, et laisser les deux désaccorder avec grâce quand le lien est coupé. À Cave di Carrara, la périphérie est un ordinateur industriel sans ventilateur dans le bureau du site, avec deux téraoctets de disque et une copie du modèle qui surveille les scies. Il met en tampon chaque forme d'onde qu'il collecte. Quand le lien est actif, il envoie des résumés et reçoit des mises à jour ; quand le lien est coupé, il continue de décider, et il note ce qu'il a décidé et pourquoi, et il téléverse tout cela quand le lien revient.

Le lien lui-même est un routeur 4G avec une antenne directionnelle sur le toit du bureau, pointée vers un pylône dans la vallée, plus un saut micro-ondes qu'un ancien propriétaire a installé et que personne n'a remplacé. Par beau temps, il délivre quatre mégabits et une latence de deux cents millisecondes. Par mauvais temps, il ne délivre rien pendant six heures. La carrière a appris à traiter la connectivité comme un navire traite la météo : non pas comme un service qui est allumé ou éteint, mais comme une condition qui est bonne, mauvaise ou impossible, et qu'il faut planifier dans les trois états.

## Neuf jours

La signature vibratoire de la scie 3 change le vingt-six juillet, à 4 h 12 du matin, et la première chose qui le remarque est la périphérie.

La poulie principale de la scie tourne à trois cents tours par minute, et elle porte un roulement de la taille d'une assiette. La périphérie échantillonne l'accéléromètre de la poulie vingt mille fois par seconde et calcule un spectre toutes les dix minutes, et pendant onze semaines le spectre a eu un pic à 87 hertz qui se tient à 1,2 millimètre par seconde et ne bouge pas. À 4 h 12, le pic est à 1,9. À 4 h 22, il est à 2,4. À 4 h 40, la vélocité globale dépasse 4,5 millimètres par seconde, ce qui est la bande d'alarme que l'usine a fixée avec son entrepreneur de maintenance deux ans plus tôt, et la périphérie fait trois choses en neuf secondes.

Elle réduit le taux de coupe de quinze pour cent, ce qui est le seul paramètre qu'elle est autorisée à toucher sur une scie, et elle augmente le débit d'eau de dix pour cent, ce qui ne coûte presque rien et gagne du temps. Elle déclenche l'alarme sur le panneau de la cabine et sur le téléphone du chef d'équipe, qui est chez lui à Carrara et ne répond pas. Et elle écrit une note qui dit, dans les propres mots de l'usine, *roulement de poulie de scie 3, piste extérieure, en hausse ; taux de coupe réduit ; lien coupé ; données mises en tampon.*

Le lien est coupé. Il l'est depuis 23 h 40 la veille, quand un orage est passé par-dessus la crête et que l'antenne a perdu le pylône. C'est la sixième panne du mois et la plus longue. La périphérie ne sait pas si la pièce est en stock à Pise, si la grue est réservée pour l'arrêt, ni ce que coûte le retard de l'échéance du studio. Elle sait une chose : que le roulement est en train de tomber en panne et que continuer à pleine cadence de coupe transformerait un remplacement de roulement en un remplacement de volant d'inertie, et elle agit en conséquence, et elle enregistre qu'elle a agi sans le cloud.

Fanti l'apprend à 5 h 55, depuis le panneau, parce que le panneau est là où la périphérie place ses alarmes et que le panneau est dans la cabine où se tient un homme. Il lit les quatre lignes, regarde le bloc, et fait l'arithmétique qu'un responsable de site fait : quinze pour cent de moins sur le taux de coupe d'une coupe de deux jours font sept heures, et sept heures sur ce bloc ne sont rien, et une poulie bloquée au milieu de la coupe, c'est un fil coincé dans un chenal et un bloc avec une entaille et une grue qui doit monter par la route.

« Laissez-le à quatre-vingt-cinq », dit-il à Tosi. « Et ne touchez pas à l'eau. »

À 11 h 38, le lien revient. La périphérie téléverse douze heures de données mises en tampon, et le cloud, qui attendait, fait en quatre-vingt-dix secondes ce que la périphérie n'a pas pu : il compare le spectre aux onze semaines d'historique, trouve le pic à 87 hertz qui croît à un rythme qui correspond aux deux pannes de roulement que le groupe a eues depuis 2019, et y met une date. Neuf jours. Pas « bientôt », pas « surveiller » : le quatre août, plus ou moins un jour, avec la panne certaine et le timing incertain.

Puis il fait le reste du travail, c'est là que réside l'argument de ce chapitre.

La pièce est un roulement à rouleaux sphériques, et le concessionnaire local à Pise en a un, parce que l'autre carrière du groupe dans la même province en a commandé deux au printemps et en a utilisé un. L'agent le réserve à 3 100 € avec un délai de dix jours, ce qui tombe le cinq août, deux jours après la date la plus précoce que la prédiction permet, et il résout cela en déplaçant la livraison et non la panne : le concessionnaire peut l'avoir à Carrara le trente et un si elle part sur le camion de nuit du distributeur de Bologne, ce qui coûte 240 € de plus et élimine tout risque.

La grue est la contrainte à laquelle personne en dehors du métier ne pense. Un bloc de vingt tonnes et un volant d'inertie qui pèse quatre tonnes nécessitent une grue mobile, et l'opérateur de grue à Carrara est réservé pour les deux premières semaines d'août par toutes les carrières de la montagne, parce qu'août est quand les carrières ferment et font leur maintenance. L'agent réserve la grue pour le quatre août à sept heures du matin, qui est le premier jour de l'arrêt, et il la réserve pour une journée entière plutôt que les quatre heures que le travail devrait prendre, parce qu'un roulement qui ne veut pas sortir de son arbre est une grue qui doit rester.

L'arrêt est la troisième chose. La carrière ferme pendant deux semaines en août, du quatre au dix-huit, et la scie dont on a besoin pour le bloc du studio est la scie qui a besoin du roulement. L'agent prend le bloc du studio et un autre sur la scie 3 le deux août, déplace les deux coupes vers la carrière partenaire de Torano, qui a une scie de la même taille et un créneau libre parce que son propre arrêt d'août commence une semaine plus tard, et réserve le transport, ce qui pour un bloc de 6,4 mètres de long signifie une remorque basse et une escorte.

Et la quatrième chose est le téléphone, qui est la partie qui garde le contrat.

Bianca Sarti dirige le studio de Milan qui a commandé le bloc, et elle a un hall à livrer en septembre et un client à qui on a dit que la pierre arrive. Elle est appelée à 12 h 20 le vingt-six juillet, par Fanti, avec le résumé de l'agent devant lui.

« Le bloc va bien », dit-il. « La scie qui le coupe ne va pas. Nous déplaçons la coupe à Torano le deux, et le bloc sera dans votre cour le neuf septembre, qui est la date de la commande. »

« Qu'est-ce qui ne va pas avec la scie ? »

« Un roulement. Il lui reste neuf jours et nous le changeons pendant l'arrêt, c'est quand nous changeons tout. »

« Et s'il tombe en panne avant ? »

« Alors il tombe en panne sur une scie qui ne coupe pas votre bloc. »

C'est la phrase pour laquelle toute la matinée a eu lieu. La séquence traditionnelle aurait eu Fanti dire autre chose, ou ne rien dire, et Sarti aurait découvert en septembre.

Voici ce que le système a écrit ce jour-là, sur deux machines en deux endroits.

```
04:12:40  scie 3 poulie : pic 87 Hz 1,2 à 1,9 mm/s ; lien coupé depuis 23:40
04:12:49  action (périphérie, locale) : taux de coupe -15 pour cent, eau +10 pour cent
04:13:02  alarme au panneau et au chef d'équipe ; données brutes mises en tampon depuis 23:40
11:38:20  lien rétabli ; tampon téléversé ; 11 semaines de spectres comparés
11:41:05  diagnostic : piste extérieure, panne le 4 août +/- 1 jour ; pièce réservée 3 100 EUR
11:52:30  action : grue réservée le 4 août 07:00, journée entière, 2 800 EUR
12:05:10  action : 2 blocs à Torano le 2 août ; date du studio maintenue au 9 sept
```

Lisez la deuxième ligne contre la quatrième. La décision qui comptait le plus, celle qui a empêché le roulement de se bloquer pendant les huit heures où le lien était coupé, a été prise par la périphérie, seule, sans connaissance de la grue ou du studio ou du prix d'un bloc. Les décisions qui avaient besoin de l'entreprise --- le diagnostic, la pièce, la grue, le réacheminement, le client --- ont été prises par le cloud vingt minutes après le retour du lien. Aucune machine n'aurait pu faire le travail de l'autre, et la conception du système est l'aveu de cela : la périphérie possède les réflexes, le cloud possède le contexte, et le journal mis en tampon est la couture entre eux.

## Ce que l'enregistrement aurait attendu

Un MES traditionnel dans une carrière est généralement un module de maintenance et un rapport de production, et il aurait fait ce pour quoi il a été construit : il aurait attendu.

Le moniteur de vibration, s'il y en avait un, aurait envoyé son alarme au système de maintenance et ouvert un bon de travail avec une priorité *élevée*, et le bon de travail serait resté dans une file derrière onze autres jusqu'à ce qu'un planificateur le regarde, ce qui arrive le lundi. L'alarme aurait dit *scie 3, vibration élevée*. Elle n'aurait pas dit *roulement, piste extérieure, neuf jours*, parce que cette phrase nécessite onze semaines d'historique, un modèle, et une comparaison avec deux pannes précédentes, et le module de maintenance n'a rien de tout cela. Il stocke l'alarme et il stocke le bon de travail et il stocke la clôture, et entre l'alarme et la clôture il y a un être humain avec une liste.

La deuxième panne est pire, et c'est la panne de la frontière. Un système traditionnel à la carrière est connecté au réseau de l'entreprise, et le réseau de l'entreprise est connecté au cloud, et quand le lien est coupé le système est un écran avec une croix rouge. L'orage à 23 h 40 aurait emporté le monitoring avec lui, et la scie aurait tourné à pleine cadence jusqu'à ce que la poulie se bloque, ce qui, d'après la panne de 2019, prend environ six jours à partir du premier changement dans le spectre. Six jours de scie arrêtée en pleine saison, un bloc avec une entaille, une perte de 28 000 € sur le bloc seul, et un technicien conduit depuis Pise à des tarifs d'urgence un dimanche.

La troisième panne est celle qui coûte le contrat plutôt que le bloc. Un système qui sait qu'un roulement est en panne mais pas à quoi sert le roulement ne peut pas réacheminer une coupe, ne peut pas réserver une grue dans un arrêt qui est dans quatre semaines, et ne peut pas dire à un studio de Milan une phrase vraie en juillet. Ces trois actes ne sont pas du monitoring. Ce sont des décisions, et elles nécessitent que le planning, le fournisseur, le calendrier et le client soient au même endroit en même temps, ce qui est la définition de la chose que ce livre a été en train de décrire.

## L'arithmétique d'un roulement

Les nombres ici sont assez petits pour être vérifiés au dos d'un bon de livraison, c'est pourquoi ils valent la peine d'être vérifiés.

Le roulement, la grue et la main-d'œuvre reviennent à 7 400 € : 3 100 € pour la pièce, 2 800 € pour la grue et son opérateur pour la journée, et 1 500 € pour les deux monteurs et les heures supplémentaires qui accompagnent un travail d'arrêt. C'est le coût total de l'intervention, et c'est un coût planifié, dans une semaine où la carrière est fermée de toute façon et où les monteurs seraient sur la montagne à faire d'autres travaux.

La panne coûte plus cher. Une poulie bloquée ruine le bloc qu'elle coupe, ce qui est 28 000 €, et elle arrête une scie pendant six jours pendant qu'une pièce est trouvée et qu'une grue est amenée sur la route. La contribution du site tourne autour de 23 000 € par jour sur ses bancs, donc six jours c'est 140 000 € de production qui n'a pas lieu, et c'est avant que le bloc ne soit compté et avant que le client ne soit informé. Les 28 000 € et les 140 000 € ne sont pas additifs au sens strict, parce que le bloc fait partie de la production, mais l'ordre de grandeur est juste et la direction ne fait aucun doute.

Sept mille quatre cent contre cent quarante mille. L'intervention coûte cinq pour cent de la panne, et elle a lieu dans une semaine où la scie allait être arrêtée de toute façon.

Il y a un cinquième nombre, qui ne va pas dans le tableau parce que ce n'est pas de l'argent. Une scie à fil qui se bloque sous charge peut lancer son fil, et un fil qui se lance est un fil à la hauteur de la poitrine d'un homme se déplaçant à trente mètres par seconde. La carrière n'a pas eu de blessure grave due à un fil lancé depuis onze ans, et la raison est en partie que les hommes se tiennent là où on leur dit de se tenir, et en partie que les machines sont arrêtées avant d'en arriver là. Un système qui prédit un roulement est aussi, d'une manière petite et peu glamour, un système de sécurité, et les hommes sur le banc le savent, c'est pourquoi personne ne discute les quinze pour cent.

## Un bloc à Polvaccio

Le métier sur cette montagne est plus vieux que n'importe quelle machine qu'elle contient, et la raison pour laquelle un bloc vaut 28 000 € est la même depuis cinq cents ans.

Michel-Ange est allé à Carrara lui-même en 1497 pour choisir la pierre pour la Pietà, et le bloc qu'il a choisi venait d'une carrière appelée Polvaccio, au-dessus de la ville. Il avait vingt-deux ans et le contrat était avec un cardinal français, et l'œuvre achevée, sculptée à Rome entre 1498 et 1499, est la seule pièce qu'il ait jamais signée. Le point de l'histoire n'est pas la sculpture. C'est la sélection. Un sculpteur de cette période choisissait son propre bloc, en personne, sur la montagne, parce que le bloc déterminait ce qui pouvait être sculpté : une veine au mauvais endroit, un défaut sous la surface, et la figure aurait dû être plus petite, ou plus fine, ou abandonnée. La pierre était la contrainte, et le premier acte de l'artiste était de la lire.

Le problème de la carrière n'a pas changé en cinq siècles. Ce qui a changé, c'est qui lit la pierre. En 1497, c'était un sculpteur avec un marteau et une vie entière à regarder. Aujourd'hui, c'est un homme avec un téléphone et un système qui a vu quatre mille blocs, et la contribution du système n'est pas qu'il est plus sage que le sculpteur. C'est qu'il n'oublie jamais un bloc, et le sculpteur oublie tout sauf ceux qu'il a sculptés.

La deuxième histoire est plus récente et bien pire, et elle parle de ce qui arrive quand personne ne possède l'historique d'un actif.

Le dix-sept octobre 2000, un train a déraillé à Hatfield, au nord de Londres, à environ cent quinze miles à l'heure. Quatre personnes sont mortes et plus de soixante-dix ont été blessées. La cause immédiate était un rail qui s'est fracturé à un ensemble d'aiguilles, et la fracture avait commencé comme un fissurage du coin de rail --- une forme de fatigue par contact roulant bien comprise et qui peut être trouvée par inspection si vous savez où chercher. L'enquête publique qui a suivi a trouvé que le régime de maintenance avait été fragmenté entre le propriétaire de l'infrastructure et ses sous-traitants, que les inspections avaient été réduites, et que la connaissance de l'état de l'actif était distribuée entre les organisations d'une manière qui signifiait qu'aucune d'entre elles ne pouvait le voir. Le propriétaire de l'infrastructure s'est effondré en administration dans l'année.

La leçon n'est pas à propos des trains, et elle n'est pas à propos de la négligence au sens ordinaire. C'est qu'un actif a une histoire, que l'histoire est la seule chose qui prédit la panne, et qu'une histoire divisée entre trois organisations avec trois bases de données n'est pas une histoire. Le roulement sur la scie 3 a une histoire aussi : onze semaines de spectres, deux pannes précédentes dans le groupe, un intervalle de remplacement, un filtre qui est nettoyé le vendredi. Quand ces choses vivent en un seul endroit, le roulement annonce sa mort neuf jours à l'avance. Quand elles vivent en quatre endroits, la poulie se bloque un mardi et tout le monde est surpris, et la surprise est la seule partie de cela qui est nouvelle.

À quatre heures de l'après-midi le quatre août, la grue soulève le volant d'inertie de la scie 3 et le pose dans la cour, et les monteurs retirent le roulement avec un extracteur hydraulique qui est dans la caisse à outils du groupe depuis 2011. La piste est bleue et piquée, et l'un des rouleaux a un point plat de la taille d'un ongle. Fanti le photographie, et la photographie va dans le dossier avec le spectre qui l'a prédit, ce qui est la seule façon dont une prédiction devient jamais une connaissance.

Le bloc pour Milan est à Torano, à moitié coupé, et il sera dans la cour du studio le neuf septembre.

Toutes les usines ne sont pas des carrières. Certaines sont six personnes dans un hangar derrière une maison, avec une machine qui a coûté plus cher que la maison, et un homme à un salon professionnel à Milan quand la machine s'arrête.
