# Chapitre 21 --- La micro-usine dans une boîte

Marta Crippa se tient derrière une table qu'elle a fabriquée elle-même, dans un hall qui sent la colle à moquette et le vernis neuf, en expliquant une charnière. Il est 11 h 14, le deuxième jour du Salone del Mobile.

La charnière est la raison pour laquelle elle est ici. C'est une charnière encastrée pour une porte de 22 millimètres, elle coûte onze euros, et c'est la différence entre une cuisine qui se ferme avec un son et une cuisine qui se ferme avec un bruit. L'acheteur devant elle dirige les achats pour un groupe hôtelier de Bolzano, et il a quarante chambres à meubler et un budget fixé en mars, et il ne s'intéresse pas à la charnière. Il s'intéresse à savoir si elle peut livrer quarante chambres d'ici novembre.

« Quarante chambres, c'est quarante cuisines », dit-elle. « Pas quarante fois la même cuisine. Quarante fois le même caisson avec quarante façades différentes. »

« Et vous pouvez faire ça ? »

« Je peux en faire quatre par semaine. Dix semaines. »

Il écrit quelque chose au dos de sa carte. Derrière eux, sur le stand voisin, une entreprise qui fabrique des lampes passe de la musique, et c'est les mêmes quatre mesures qu'elle joue depuis dix heures, et Marta a cessé de l'entendre, ce qui est une forme d'endurance.

Son téléphone est dans la poche de sa veste, en mode silencieux, et à 11 h 20 il se met à vibrer contre sa hanche, et elle ne le sort pas, parce que l'acheteur est en pleine phrase et que la phrase concerne la livraison. Il vibre à nouveau à 11 h 21. À 11 h 22, elle le sort, voit le nom, et dit : « Excusez-moi. C'est mon atelier. »

Ivo Sala est l'opérateur CNC chez Legno Vivo, et il y est depuis neuf ans, et il dit quatre mots.

« L'axe Z est mort. »

## Une machine, six personnes

Une micro-usine est une usine assez petite pour être le problème d'une seule personne.

Legno Vivo compte six employés et environ 1,8 million d'euros de chiffre d'affaires, qu'elle réalise en fabriquant des cuisines et des meubles pour des architectes et, occasionnellement, pour un groupe hôtelier qui veut quarante chambres. Elle a deux sites : l'atelier derrière la maison de Marta, où se trouvent la fraiseuse CNC et les établis de montage, et un atelier de finition à six kilomètres de là, dans un hangar qui appartenait autrefois à un ébéniste, où ont lieu le laquage et le placage parce que l'odeur et le risque d'incendie n'ont pas leur place à côté d'une maison.

La production est à la commande et les séries sont petites. Une cuisine est une série. Un bureau d'accueil est une série. Une série de quatorze tables pour un espace de coworking est une grosse commande, et elle prend une semaine. Rien n'est fait pour le stock, sauf les caissons standards, qui sont découpés pendant les semaines creuses et stockés à plat, et même ceux-ci sont découpés en trois tailles plutôt que dix parce que trois tailles couvrent la plupart de ce que demandent les architectes.

La contrainte est la fraiseuse. C'est une machine trois axes avec un plateau de 3,6 sur 2 mètres et une broche de 12 kilowatts, elle a coûté 180 000 euros, et c'est la seule machine de l'entreprise capable de découper un panneau profilé. La scie peut couper des rectangles. Le plaqueur de chants peut les chanter. La fraiseuse découpe les courbes, les encoches, les logements de charnières, les passages de câbles et la forme d'une porte qui n'est pas un rectangle, et sans elle l'entreprise peut encore faire des boîtes. Elle ne peut pas faire les choses que les architectes achètent.

Et l'entreprise n'a pas de MES. C'est la première chose à comprendre dans ce chapitre, et ce n'est pas une omission. Un MES, au sens où ce livre a utilisé ce mot, coûte plus cher que la fraiseuse, prend un an à mettre en œuvre et nécessite quelqu'un pour en être responsable. Une entreprise de six personnes n'a personne pour en être responsable. Marta est la propriétaire, la commerciale, la planificatrice, l'acheteuse et la personne qui répond au téléphone quand la banque appelle, et elle n'a pas de personne de rechange, et elle n'a pas d'année de rechange.

Ce qu'elle a à la place, c'est un abonnement. Il y a six mois, elle a commencé à payer 400 euros par mois pour un système qui réside dans le centre de données de quelqu'un d'autre et qui fait quatre choses : il prend les demandes qui arrivent par e-mail et les transforme en devis ; il prend les commandes et les transforme en liste de découpe ; il met la liste de découpe en séquence pour la fraiseuse et l'atelier de finition ; et il rédige les documents — le devis, la confirmation, le bon de livraison, la liste de découpe pour l'établi. Il est configuré, non programmé : Marta a construit la grille tarifaire elle-même en un après-midi, avec le prix du mètre carré de chaque panneau, le coût d'une heure de fraiseuse, le coût d'une heure de laquage, et une marge en dessous de laquelle elle ne veut pas descendre.

Voilà à quoi ressemble le cluster d'architecture de ce livre lorsqu'il est réduit à six personnes. Le cloud n'est pas une mode ; c'est la seule façon pour une entreprise de cette taille d'avoir un système du tout, parce que l'alternative est un serveur dans le bureau que personne ne sauvegarde. La configuration low-code n'est pas un raccourci ; c'est la seule façon pour le système de parler son métier, parce que les mots qui comptent dans son atelier sont *mélaminé*, *placage*, *chant*, *sens du fil*, et aucun modèle de données de fournisseur ne les a jamais contenus. Et le support multi-sites n'est pas une fonctionnalité d'entreprise ; c'est la différence entre une liste de découpe qui sait que les panneaux doivent aller à l'atelier de finition jeudi et une liste de découpe qui ne le sait pas.

Le devis est la partie qui paie l'abonnement. Marta reçoit entre quatre et neuf demandes par semaine, de la part d'architectes, d'un showroom de cuisines à Monza qui lui transmet les travaux qu'il ne veut pas, et du site web. Chaque demande est un dessin ou une photographie et une phrase, et chacune lui prenait autrefois quarante minutes à chiffrer, le soir, après la fermeture de l'atelier. Maintenant, le système lit le dessin, extrait les panneaux et les opérations, applique la grille tarifaire, et produit un devis avec son en-tête, et elle le vérifie et l'envoie. La vérification prend six minutes. La différence entre quarante minutes et six, quatre fois par semaine, c'est la différence entre une femme qui a une soirée et une femme qui n'en a pas.

## L'axe Z

Le code de défaut est sur l'écran de la commande de la fraiseuse, et Ivo Sala le lit par-dessus le bruit de l'atelier, qui à 11 h 20 est le bruit d'un extracteur de poussière et d'une broche qui ralentit.

« Défaut de drive. Axe Z. Il ne veut pas référencer. »

« Tu l'as réinitialisé ? »

« Deux fois. Il revient. »

« Ne touche plus à rien. J'arrive. »

Elle n'arrive pas. C'est la décision qu'elle prend dans les quatre secondes après avoir rangé le téléphone dans sa poche, debout derrière une table avec un acheteur devant elle et dix mille personnes dans le hall autour d'elle, et cela vaut la peine de s'y arrêter, parce que c'est tout le chapitre.

L'ancien calcul est simple et c'est le calcul que fait chaque propriétaire en Italie. Le salon coûte 4 000 euros — le stand, les lumières, les échantillons, l'hôtel, le parking — et il produit les leads de l'année, c'est-à-dire le travail pour l'hiver. Un jour au salon vaut plus qu'un jour dans l'atelier, et un jour dans l'atelier vaut 7 200 euros. Alors le propriétaire ne quitte pas le salon. Le propriétaire rentre chez lui à neuf heures, conduit jusqu'à l'atelier, regarde la machine dans le noir, appelle le concessionnaire le matin, et perd la soirée. Ce que le propriétaire ne peut pas faire, c'est être aux deux endroits, et la machine se moque du salon.

Le système travaille déjà. La commande de la fraiseuse est sur le réseau de l'atelier, et l'alarme est parvenue au système quatre secondes après être arrivée sur le téléphone d'Ivo. Au moment où Marta a dit au revoir à l'acheteur de Bolzano et s'est rendue au bord du hall où le bruit est supportable, le système a déjà fait les trois premières choses.

Il a arrêté le travail. Le job 2407, une cuisine pour une villa à Cantù, est à 62 %, ce qui signifie que les panneaux de caisson sont découpés et que les façades ne le sont pas. Il a marqué le job comme en attente, pas comme échoué, parce que les panneaux sur le plateau sont bons et qu'un système qui jette des panneaux bons est un système qui ne s'est jamais tenu devant un établi.

Il a regardé la semaine. Il y a cinq jobs sur la fraiseuse d'ici vendredi : 2407, la cuisine ; 2408, un bureau d'accueil pour un cabinet dentaire à Seregno ; 2409, quatorze plateaux de table pour l'espace de coworking à Milan ; 2410, un mur de bibliothèque pour une maison en Brianza ; et 2411, une porte de remplacement pour un client qui attend depuis juin. Il a vérifié ce que chacun nécessite de la fraiseuse et ce qu'il nécessite de l'atelier de finition, et il a découvert que 2408 et 2409 sont des rectangles, ce qui signifie que la scie peut les couper et que la fraiseuse n'a pas à le faire.

Il a vérifié la pièce. Le drive de l'axe Z est un servo drive que le concessionnaire de Bologne garde en stock, parce que c'est le même drive qui se trouve dans trois mille machines de ce modèle, et il coûte 2 380 euros et peut être chez un coursier à huit heures du matin et en Brianza à dix heures. Ivo en a remplacé un auparavant, en 2021, et cela lui a pris deux heures et un appel au technicien du concessionnaire, et le système le sait parce que l'intervention est dans l'historique de la machine, qui est le seul type de mémoire qui rende une prédiction possible.

Puis il fait les quatre choses qu'une personne aurait faites, dans l'ordre où une personne les aurait faites, en environ neuf minutes.

Il re-planifie la semaine. La fraiseuse revient demain à midi, si le coursier est à l'heure, et la première chose qu'elle découpe est 2407, parce que 2407 est le seul job dont la date a un tiers derrière elle : la cuisine est due à la villa vendredi, l'architecte a un carreleur réservé pour lundi, et une cuisine qui arrive lundi coûte une journée de carreleur et la confiance d'un client. Le bureau d'accueil passe du jeudi matin au jeudi après-midi, ce qui est dans sa date promise. Les plateaux de table vont à la scie, qui peut les couper vendredi matin pendant que la fraiseuse fait les façades. Le mur de bibliothèque passe à la semaine prochaine, ce qui est dans sa date promise. La porte passe au jeudi soir, ce qui n'est pas dans sa date promise, et c'est une décision que le système n'est pas autorisé à prendre, alors il la signale.

Il commande la pièce, et il réserve le coursier, et il met les deux sur le compte chez le concessionnaire que Marta utilise depuis six ans, dans la limite qu'elle a fixée : 2 500 euros sans appel. Le drive coûte 2 380 euros.

Il écrit les deux messages. Le premier est pour Ornella Ferri, l'architecte qui a commandé la cuisine de Cantù, et il dit ce qui s'est passé, ce que cela lui coûte (rien), quelle est la nouvelle séquence, et à quelle heure vendredi la cuisine sera à la villa. Le second est pour le cabinet dentaire de Seregno, dont le bureau est décalé de quatre heures, et il dit la même chose sous une forme plus courte. Marta lit les deux sur son téléphone, change un mot dans le premier — elle n'aime pas la phrase *nous nous excusons pour la gêne occasionnée*, et elle l'a déjà dit — et les envoie. Puis elle appelle Ferri elle-même, parce qu'une cuisine qui a décalé d'un jour est une conversation, et la conversation est la sienne.

Et il chiffre trois jobs. Il y a trois demandes dans la boîte de réception de la nuit précédente : un bureau d'accueil pour un cabinet de kinésithérapie, un ensemble d'étagères pour une librairie à Lecco, et une table pour une salle de réunion. Le système a chiffré les trois à partir de la grille tarifaire et a rédigé trois devis, et ils sont dans le dossier des brouillons en attendant qu'elle les lise.

Elle les lit debout, dans l'allée, avec son pouce, et en envoie deux et en retient un, parce que le troisième est une table avec un plateau de 3,4 mètres en chêne massif et elle ne croit pas au dessin : un plateau aussi long en chêne massif va voiler, et elle veut parler à l'architecte avant d'y mettre un prix. Ce jugement n'est pas dans la grille tarifaire et ne le sera jamais, et le système ne prétend pas le contraire. Il met le devis dans un dossier appelé *en attente, nécessite un appel* et il met une note sur son écran pour lundi.

À 12 h 40, elle est de retour au stand, et l'acheteur de Bolzano revient avec un collègue, et ils parlent de quarante chambres pendant une heure.

Le relevé du système de la matinée est assez court pour être lu dans l'allée.

```
11:20:44  fraiseuse : défaut de drive axe Z ; job 2407 en attente à 62 pour cent
11:21:10  semaine re-planifiée : 2408 et 2409 à la scie ; 2410 à la semaine 32
11:26:30  pièce : drive à Bologne, 2 380 EUR, coursier 10 h jeudi
11:31:02  action : 2407 d'abord à la fraiseuse au redémarrage ; créneau de finition vendredi 07 h
11:33:40  2411 porte : date compromise d'un jour ; signalée, non décidée
11:38:20  devis : 3 demandes chiffrées, 2 envoyés, 1 retenu pour un appel
12:04:10  appels : Ferri par la propriétaire, vendredi 15 h convenu ; message Seregno envoyé
```

Sept lignes, et deux d'entre elles sont celles qui comptent. La cinquième est une décision que le système a refusé de prendre, parce qu'une promesse à un client n'est pas dans son enveloppe, et ce refus est ce qui rend le reste du journal digne de confiance. La septième enregistre qui a passé l'appel, parce que la voix au téléphone doit être celle de la propriétaire, et un système qui oublie cela est un système qui un jour dira la mauvaise chose en son nom.

## Ce que le relevé aurait fait

Un MES traditionnel n'aurait rien fait, parce qu'une micro-usine n'en achète pas.

Ce n'est pas une blague aux dépens du logiciel. C'est un fait économique, et c'est la raison pour laquelle ce chapitre est dans le livre. Le MES a été conçu pour une usine avec un responsable de production, un responsable qualité, un planificateur de maintenance et un service informatique, et son prix reflète le coût de les servir. Une entreprise de six personnes ne peut pas acheter un système dont la mise en œuvre coûte plus cher que sa machine, et donc elle n'en achète pas, et donc tout l'appareil de l'Industrie 4.0 — l'historien, le tableau de bord OEE, la traçabilité, le moteur de planification — a été, pour la plupart des entreprises manufacturières en Europe, quelque chose qui arrive aux autres.

Ce que la micro-usine a à la place, c'est le téléphone de la propriétaire et un agenda papier. Le mode de défaillance de cet arrangement est bien connu et ce n'est pas de la stupidité. C'est que la propriétaire est le seul endroit où l'information se rencontre : le carnet de commandes, la machine, le fournisseur, le client, le coursier. Quand la propriétaire est à un salon, l'information cesse de se rencontrer. La machine tombe en panne mercredi et la décision attend jusqu'à mercredi soir, et la décision qui attend est toujours la même : quel client décevoir.

Alors la séquence sans système est celle-ci. Ivo appelle. Marta dit qu'elle vient, ou dit qu'elle appellera le concessionnaire, et dans les deux cas les deux heures suivantes sont passées au téléphone au lieu d'être passées sur le stand. Le concessionnaire est fermé pour le déjeuner, ou a la pièce mais pas le coursier, ou a le coursier mais pas la pièce avant lundi. La cuisine glisse, parce que personne n'a re-planifié la semaine et que la fraiseuse découpera dans l'ordre que dit l'agenda papier, et l'agenda papier dit le bureau d'accueil d'abord parce que le bureau d'accueil a été réservé en premier. L'architecte est informé jeudi que vendredi n'est pas possible, et l'architecte a un carreleur, et le carreleur a un autre travail lundi, et la cuisine arrive mardi.

Le coût de cela n'est pas les 2 380 euros pour le drive. C'est une journée de salon, deux leads qui n'ont pas été suivis, une cuisine livrée avec trois jours de retard, et une phrase dans la prochaine conversation de l'architecte avec un client : *ils sont bons, mais il faut les relancer*.

Et il y a un second coût plus difficile à voir, c'est que la propriétaire n'a jamais de soirée. Les quarante minutes par devis, quatre fois par semaine, font cent quarante minutes par semaine du seul temps qu'elle a, et c'est le temps pendant lequel elle aurait autrement pensé à l'entreprise au lieu de travailler dedans. C'est ce qu'un système achète à une entreprise de cette taille : non pas l'automatisation d'une décision, mais le retour des heures pendant lesquelles les décisions sont prises.

## L'arithmétique d'un mercredi

Les chiffres dans une entreprise de cette taille sont petits, et ce sont les seuls chiffres que la propriétaire utilise réellement.

1,8 million d'euros de chiffre d'affaires sur environ 250 jours ouvrables font 7 200 euros par jour, et dans un atelier où la matière représente un tiers du prix, le loyer est payé que la fraiseuse tourne ou non, et les six personnes sont sur la paie que la machine découpe ou non, la majeure partie de cette journée est de la marge contributive. Une journée d'arrêt n'est donc pas une perte de profit ; c'est une perte de la journée, ce qui est pire, parce que les coûts fixes continuent de courir tandis que la production ne suit pas.

Le salon coûte 4 000 euros et c'est le marketing le moins cher que l'entreprise fasse, parce que les leads qu'il produit en cinq jours sont le travail pour l'hiver. C'est pourquoi la décision à 11 h 20 compte : quitter le salon pour se tenir dans un atelier à regarder un axe mort coûte 4 000 euros plus les leads, et cela ne répare pas la machine, parce que la pièce est à Bologne de toute façon.

L'intervention coûte 2 380 euros pour le drive et environ 300 euros pour le coursier et la gestion du compte, et elle se produit dans une fenêtre qui allait déjà être un changement d'outil. Le re-plan ne coûte rien sauf la réflexion, parce que la réflexion est ce que le système a fait pendant que Marta disait au revoir à l'acheteur.

Et la relation qui a été protégée vaut environ 90 000 euros sur trois ans, ce que le travail de l'architecte a valu à Legno Vivo depuis 2021 : deux cuisines, une bibliothèque, un bureau d'accueil, et les recommandations qui sont venues avec eux. Quatre-vingt-dix mille euros sur trois ans font trente mille par an, ce qui fait quatre jours de production de l'atelier, ce qui fait moins d'une semaine. C'est l'arithmétique que les propriétaires portent dans leur tête et n'écrivent jamais : un client ne vaut pas un job, un client vaut quelques jours par an aussi longtemps qu'il reste, et le coût de décevoir un client se mesure en années, pas en livraisons.

L'abonnement du système coûte 4 800 euros par an. Les trois devis qu'il a chiffrés ce mercredi, si deux d'entre eux aboutissent, valent environ 19 000 euros. Ce n'est pas l'argument pour l'abonnement, parce qu'un abonnement n'est pas payé par une bonne semaine. L'argument est que le mercredi a eu lieu, et que la propriétaire en a entendu parler dans une allée du salon et n'a pas eu à partir.

## La fraiseuse et le district

La machine au centre de ce chapitre est la raison pour laquelle la petite usine dans cette partie de l'Italie est encore vivante, et son histoire est courte.

La Brianza, la bande de pays au nord de Milan, fabrique des meubles depuis le XVIIIe siècle, et au milieu du XXe siècle elle était devenue la concentration la plus dense d'ébénistes, de fabricants de chaises et de tapissiers d'Europe. Les entreprises étaient petites et nombreuses, et elles travaillaient les unes pour les autres : un atelier avec un bon tour fabriquait des pieds pour quatre voisins, un atelier avec une cabine de pulvérisation laquait pour six. Le district n'était pas un plan. C'était un ensemble d'habitudes, et les habitudes étaient l'infrastructure.

Le Salone del Mobile a commencé en 1961, à Milan, et il a fait quelque chose à ce district qu'aucune politique industrielle n'avait réussi : il a mis le petit atelier devant le monde une fois par an, et il a fait en sorte que les acheteurs du monde passent devant le stand du petit atelier. Une entreprise de six personnes avec une bonne idée pouvait être vue par un acheteur de Chicago, et une entreprise de six cents personnes pouvait en être embarrassée.

La machine qui a rendu cela durable était la fraiseuse CNC. La commande numérique est arrivée dans les années 1950, dans les usines d'avions, avec une bande perforée et un budget qu'aucun ébéniste ne pouvait imaginer. Elle est arrivée dans le travail du bois dans les années 1970 et dans le petit atelier dans les années 1990, et quand elle l'a fait, elle a changé l'économie de la série. Une porte profilée, un bureau d'accueil courbe, un panneau avec une centaine de logements de charnières : cela avait été le travail d'un homme qualifié avec un gabarit et une journée, et cela est devenu le travail d'une machine avec un fichier et une heure. Ce que la machine ne pouvait pas faire, c'était décider quoi couper, dans quel ordre, pour quel client, à quel prix. Cette partie est restée avec la personne, et la personne est restée avec l'entreprise, et c'est pourquoi l'entreprise est restée petite.

La micro-usine n'est donc pas une nostalgie. C'est une forme de production avec une base technique spécifique : des machines flexibles bon marché plus un jugement qualifié coûteux, organisées autour d'une personne qui peut tenir tout cela dans sa tête. Ce que ce livre a soutenu, chapitre après chapitre, c'est que la personne peut maintenant recevoir un système qui tient les parties qu'elle ne peut pas, et que ce système n'a pas à être un MES avec un M majuscule et une année de consultants. Cela peut être un abonnement et une grille tarifaire et une fraiseuse qui signale son propre code de défaut.

À quatre heures vendredi après-midi, la cuisine est sur le camion, et Ornella Ferri est à la villa avec le carreleur, et le carreleur commence lundi. Marta est encore au salon, au cinquième jour, et l'acheteur de Bolzano a envoyé un bon de commande pour les quatre premières chambres.

Une micro-usine mise sur la flexibilité, et elle gagne le pari en pouvant changer la semaine un mercredi matin sans fermer l'atelier. Un fabricant sous contrat ne peut pas faire ce pari. Il mise sur le rendement, sur une seule ligne tournant à un seul chiffre, et un dixième de pour cent est un salaire.
