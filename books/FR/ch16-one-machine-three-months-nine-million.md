# Chapitre 16 --- Une machine, trois mois, neuf millions

Il y a un trou dans le hall d'assemblage chez Bertolini Impianti. Il est 6 h 55 un lundi de la huitième semaine, et le trou est là où le cadre moulé devrait être.

Le trou est la baie trois, et ce n'est pas un trou dans le sol. C'est un trou en forme de machine : un rectangle de craie sur le béton de onze mètres sur trois, deux tréteaux en acier aux extrémités, un jeu de boulons d'ancrage dans des manchons en papier, et au-dessus, garée et en attente, une grue portique avec son crochet à hauteur de poitrine. Autour du trou, le hall est plein. La baie un a une emballeuse à moitié construite, ses panneaux en acier inoxydable appuyés contre un tréteau dans l'ordre où ils seront installés. La baie deux a une machine au milieu de sa phase électrique, un homme sur une échelle avec un passe-câbles, et l'odeur d'huile de coupe provenant de la zone d'usinage au bout du bâtiment. La baie quatre a une machine presque terminée, enveloppée dans du film étirable de la taille vers le bas comme quelque chose préparé pour un voyage.

Sofia Bertolini parcourt le hall à cette heure parce que le hall lui dit la vérité d'une manière que le rapport de projet ne fait pas. Elle a trente-quatre ans et elle gère ces projets depuis six ans, et elle a appris que le rapport est un résumé d'intentions tandis que le sol est un résumé de faits. La baie trois est un fait. Le cadre qui y va est une fonte, cinq tonnes de fonte, commandée en février à une fonderie de Modène, promise pour la fin de la septième semaine, et elle n'est pas là.

Une machine d'emballage comme celle de la baie trois n'est pas un produit au sens où un gobelet est un produit. C'est un projet avec un numéro de série. C'est neuf millions quatre cent mille euros, cela prend quatre-vingt-dix jours de la publication des dessins au test d'acceptation en usine, et elle est construite pour une entreprise alimentaire en Bavière qui a l'intention de l'installer dans une usine qui est actuellement un champ avec une dalle. La machine remplira, scellera et mettra sous carton huit mille barquettes par heure. Ce sera la seule de son genre, parce que la barquette du client n'est pas comme les autres barquettes, et la ligne du client n'est pas comme les autres lignes, et toute la raison d'être de Bertolini est que quelqu'un doit construire la chose qui n'existe pas encore.

À 6 h 55, la machine est dans les temps. Bertolini le sait parce qu'elle a vérifié à 6 h 40, et le planning le disait, et le planning a été juste pendant huit semaines, ce qui dans ce métier est une sorte de miracle. À 9 h 20, le téléphone sonne et le miracle prend fin.

## Une commande, une nomenclature

La forme de production s'appelle l'ingénierie sur commande, et le nom est exact d'une manière dont la plupart des noms dans la fabrication ne le sont pas. Le client ne commande pas une machine à partir d'un catalogue. Le client commande une machine qui doit être conçue, et la conception fait partie de la commande, et la commande est une seule unité.

Tout dans l'usine découle de cela. Il n'existe pas de nomenclature standard, parce qu'il n'existe pas de machine standard. Il y a une nomenclature pour la commande 214, et elle comporte 4 300 lignes, et 900 d'entre elles sont uniques à cette machine, et certaines ont été créées le mois dernier. Le gammes de fabrication est unique aussi : la séquence d'opérations qui transforme l'acier et les composants achetés en machine 214 existe une seule fois, pour cette commande, et ne sera jamais utilisée à nouveau sous cette forme exacte.

Cela change ce que le logiciel doit faire. Dans une verrerie, le MES protège un rythme ; dans une usine comme Bertolini, il n'y a pas de rythme à protéger, parce qu'il n'y a pas de répétition. Ce qu'il y a, à la place, c'est une chaîne de dépendances, et le travail du système est de savoir quel maillon est porteur. Le cadre est un maillon. La boîte de vitesses est un maillon. L'approbation des dessins électriques par le client est un maillon. La grue qui soulève le cadre dans la baie est un maillon, et elle est réservée pour un jour précis, et si le cadre n'est pas là, la grue n'est pas là non plus, parce qu'elle va sur un autre chantier.

La discipline qui nomme cela est la chaîne critique, qu'Eliyahu Goldratt a décrite à la fin des années 1990 comme une application de sa théorie des contraintes à la gestion de projet. L'idée est simple et elle est inconfortable. Chaque tâche dans un plan de projet comporte une marge de sécurité cachée, parce que la personne qui l'estime sait que les choses tournent mal et gonfle l'estimation. Lorsque les tâches sont enchaînées, les marges ne s'ajoutent pas à la sécurité ; elles s'ajoutent au retard, parce qu'une tâche qui termine tôt est suivie par une tâche qui commence tard, et la marge est consommée par l'espace entre elles plutôt que par le travail. La méthode de la chaîne critique retire les marges des tâches individuelles et les place dans un seul tampon à la fin de la chaîne, puis gère le tampon comme un chiffre : combien en a été consommé, par qui, et pourquoi.

Pour la machine 214, la chaîne critique va de la publication des dessins à la fabrication, l'assemblage et le test d'acceptation en usine. Le cadre y est, et le cadre n'a pas de marge, ce qui est une façon polie de dire que tout jour où le cadre est en retard est un jour où la machine est en retard.

![Diagramme](../../assets/diagrams/d16-project-phases.FR.svg)

L'autre chose qui est différente ici, c'est le document. Dans une usine qui fabrique mille pièces identiques, le dessin est une référence. Dans une usine qui fabrique une seule machine, le dessin est le produit, et la machine est le dessin rendu physique. Ainsi, la documentation n'est pas du papier autour du travail ; elle est le travail. Il y a 1 900 dessins pour la machine 214, et chacun a une révision, et la révision sur l'atelier doit être la révision du bureau, sinon un homme perfore un trou là où le design précédent avait un moyeu.

C'est ce qu'est une modification d'ingénierie : une décision de rendre le dessin différent, prise après le début des travaux. Elle arrive sous forme d'ECN, un avis de modification d'ingénierie, avec un numéro, une raison et une effectivité, et l'effectivité est la partie difficile. Un changement facile en semaine deux est coûteux en semaine neuf, parce qu'en semaine neuf le matériau est découpé. Le travail du système est de savoir, pour chaque changement, quelles pièces physiques il touche et lesquelles il ne touche pas, et de rendre la réponse vraie sur l'atelier avant qu'elle ne soit vraie sur l'écran.

Et la dernière chose est le numéro de série. La machine 214 est une seule unité avec une seule histoire, et l'histoire est le dossier tel que construit : chaque sous-ensemble, chaque test, chaque non-conformité, chaque retouche, chaque certificat, liés au numéro et conservés pendant vingt ans, parce que le client vendra des barquettes pendant vingt ans et appellera Bertolini à chaque fois que quelque chose grince.

## La fonderie de Modène

Le téléphone sonne à 9 h 20, et c'est Bassi, qui possède la fonderie de Modène, et qui a soixante et un ans et coule pour Bertolini depuis dix-neuf ans.

« Sofia. Le cadre a craqué dans le moule. »

« Répète ça. »

« Il a craqué pendant le refroidissement. Une déchirure à chaud, sur la troisième jambe. Ce n'est pas une petite fissure, c'est une jambe. Il faut refaire le modèle et refondre. Trois semaines. »

« Bassi, la machine est dans le hall. La baie est vide. La grue est réservée pour jeudi. »

« Je sais. Je suis désolé. Trois semaines. »

Elle raccroche et reste dans le couloir, la main encore sur le combiné. Trois semaines sur un projet de quatre-vingt-dix jours, c'est un tiers du projet. Elle fait le calcul que tout chef de projet fait dans les dix premières secondes, qui est le calcul de la clause pénale : 2 % de la valeur du contrat par semaine de retard, plafonné à 10 %. 2 % de 9,4 millions d'euros, c'est 188 000 euros par semaine, et trois semaines, c'est 564 000 euros, et c'est avant que quiconque compte la ligne du client qui reste inactive dans un champ en Bavière.

Klaus Wagner est dans le hall quand elle revient. Wagner est l'ingénieur résident du client, envoyé de Bavière pour la durée de la construction, et il a un bureau de la taille d'un placard à côté du hall d'assemblage et l'habitude d'apparaître exactement au mauvais moment, ce qui est son travail.

« Le cadre ? » dit-il.

« Déchirure à chaud. Trois semaines. »

Wagner regarde la baie trois un moment. Ce n'est pas un homme théâtral, et il ne dit rien sur les pénalités, parce qu'il n'en a pas besoin.

« Alors nous sommes en retard », dit-il.

« Alors nous sommes en retard », dit Bertolini, « à moins que nous ne le soyons pas. »

À 9 h 24, alors qu'ils sont toujours debout devant le rectangle de craie, l'agent appelle le portable de Wagner. Il appelle l'ingénieur du client et non le directeur de l'usine, parce que la première décision à prendre est celle du client. Dans les quatre minutes depuis l'appel de Bassi, il a fait cinq choses : il a confirmé le retard par écrit avec la fonderie, il a reconstruit la séquence d'assemblage autour du cadre manquant, il a calculé ce que la nouvelle séquence fait au test d'acceptation en usine, il a ouvert une seconde source pour les fontes, et il a rédigé le changement que le retard rend possible.

Le réordonnancement est la partie qui importe et la partie difficile à expliquer à quelqu'un qui n'a pas construit de machine. L'assemblage de la 214 était prévu comme une séquence : cadre d'abord, puis le groupe motopropulseur, puis les armoires électriques, puis l'hydraulique, puis les carters, puis le test. Avec le cadre manquant, la première étape ne peut pas commencer, et un plan qui respecte la séquence s'arrête. Mais la séquence n'est pas le seul ordre dans lequel le travail peut être fait. Les armoires électriques peuvent être construites et câblées sur un établi, car elles se boulonnent au cadre à la fin. Le groupe hydraulique peut être assemblé et testé sur son propre patin. Les panneaux de carters peuvent être découpés et peints. Ce qui ne peut pas être fait, c'est l'alignement du groupe motopropulseur, qui a besoin que le cadre soit là et de niveau.

Alors l'agent n'arrête pas le projet. Il déplace 340 heures de travail hors de la chaîne critique et sur l'établi, où elles peuvent s'exécuter en parallèle avec la fonderie, et il laisse l'alignement et l'assemblage final là où ils sont, à la fin, en attendant le cadre. L'effet sur la date du test n'est pas de trois semaines. Il est de neuf jours, parce que neuf jours est la quantité de travail qui ne peut vraiment pas être déplacée.

À 9 h 41, il ouvre une seconde source. Il y a une fonderie à Brescia, Corradi, qui a déjà coulé pour Bertolini et qui a de la capacité en juillet, et l'agent lui envoie les dessins des trois prochains cadres de cette famille, pas celui de Modène, et demande un devis et une date. Le devis revient à 7 000 euros de plus par cadre. C'est le prix de ne pas avoir un point de défaillance unique, et c'est un prix qui paraît différent le jour où le point unique échoue.

À 10 h 05, il ouvre l'ECN-311. Le palier de support du côté entraînement a été l'objet d'une longue dispute entre le service d'ingénierie de Bertolini et celui du client, parce que le design original a un mode de vibration au sommet de la plage de vitesse, et la correction est un palier plus lourd qui aurait nécessité de re-usiner le cadre. Le cadre est de toute façon refondu. Le changement peut être fait pour le coût d'une révision de dessin et d'un nouveau modèle, au lieu du coût d'une retouche.

Wagner prend l'appel debout dans le hall, et il pose trois questions, et la troisième est celle qui compte.

« Si nous acceptons neuf jours, que dis-je à mon conseil d'administration ? »

« Dis-leur que le test est le vingt et un juin et la livraison le vingt-six juin, qui est la date contractuelle, parce que nous utiliserons la marge dans la phase d'expédition et d'installation. Et dis-leur que le palier de support est révisé, et que le mode de vibration a disparu, sans frais. »

Il y a une pause sur la ligne, et Bertolini, qui regarde le visage de Wagner, voit le moment où le calcul atterrit. Neuf jours sur le test, zéro jour sur la livraison, et un défaut corrigé gratuitement est une meilleure histoire que trois semaines de retard et un problème de vibration découvert en Bavière.

« Envoie-moi le jalon révisé par écrit », dit Wagner. « Aujourd'hui. »

## Ce qu'aurait dit le diagramme de Gantt

Un MES traditionnel aurait fait ce que font les systèmes de projet, c'est-à-dire colorer la barre en rouge.

À 9 h 20, la tâche du cadre aurait été déplacée, la date de fin aurait glissé, et chaque tâche dépendante aurait glissé avec elle, et le diagramme de Gantt aurait montré une cascade de barres rouges se terminant par un test d'acceptation en usine trois semaines plus tard que prévu. Ce n'est pas rien. Une cascade de barres rouges est une déclaration vraie sur le plan, et c'est la déclaration dont un chef de projet a besoin pour commencer à travailler.

Mais le graphique aurait été une image de la conséquence, pas une proposition sur la cause. Il n'aurait pas su que 340 heures d'assemblage pouvaient être déplacées sur l'établi, parce que cette connaissance réside dans le gammes de fabrication et dans la tête des monteurs, et le gammes de fabrication dans le système disait *cadre d'abord*. Il n'aurait pas appelé la fonderie de Brescia, parce que la fonderie est un enregistrement de fournisseur, pas une décision. Il n'aurait pas ouvert l'ECN, parce que l'ECN est une conversation entre deux services d'ingénierie. Et il n'aurait pas appelé Wagner, parce que l'ingénieur du client est une personne, et le système n'avait pas de téléphone.

Alors le chef de projet serait revenu du hall, aurait regardé les barres rouges, et aurait commencé à téléphoner. Elle aurait passé deux jours au téléphone : avec la fonderie, pour voir si trois semaines pouvaient devenir deux ; avec le client, pour demander un report ; avec son propre responsable de production, pour voir si la baie pouvait être utilisée pour autre chose en attendant. Deux jours n'est pas une exagération ; c'est ce que produit l'arithmétique d'un projet comme celui-ci, parce que chaque appel doit être préparé, et chaque réponse change le plan, et le plan doit être redessiné avant le prochain appel.

À la fin des deux jours, elle aurait obtenu la plupart de ce que l'agent a obtenu en quarante-cinq minutes, et elle l'aurait obtenu plus tard, et le retard aurait été de trois semaines au lieu de neuf jours, et la pénalité aurait été de 564 000 €, et le palier de support serait toujours l'ancien.

Voici le journal.

```
09:22:14  frame FC-214-01: hot tear at casting; foundry quotes 21 days
09:22:40  critical chain: frame float 0; FAT W11 exposed; penalty 564k
09:23:05  action: 340 h of assembly moved to bench; bay 3 sequence rebuilt
09:23:31  action: FAT 12 June to 21 June; delivery 26 June held on shipping float
09:24:02  call: Wagner, 6 min 20 s; revised milestone proposed, written to follow
09:41:10  second source: Corradi, Brescia; frames 2 to 4 at +7k each
10:05:22  ECN-311 opened: bearing housing rev C; pattern change, no rework
```

Sept lignes, et les deux premières sont la situation et les cinq dernières sont la réponse. Une personne les lisant à la fin de la journée peut reconstruire toute la décision, ce qui est le test que j'appliquerais à n'importe quel journal.

L'objection ici est différente de celles des chapitres précédents, et elle vient du service d'ingénierie. Un système qui réordonne l'assemblage, qualifie une seconde fonderie et ouvre une modification d'ingénierie dans la première heure est un système qui prend trois décisions qui appartiennent à trois personnes différentes. Le responsable de production possède la séquence. Le responsable des achats possède la seconde source. L'ingénieur en chef possède l'ECN. Qu'est-ce qui donne à un agent le droit de toucher aux trois ?

Rien, à moins que l'enveloppe ne le dise, et l'enveloppe chez Bertolini est rédigée d'une manière qui vaut la peine d'être décrite parce qu'elle est la plus conservatrice de ce livre. L'agent peut réordonner le travail dans le hall tant qu'il ne change pas une date de test ou une promesse client ; c'est l'autorité déléguée du responsable de production, exercée toutes les heures. Il peut demander un devis à un fournisseur agréé mais ne pas passer une commande au-dessus de 25 000 € ; les cadres de Corradi sont allés au responsable des achats à 11 h avec une recommandation jointe. Et il peut ouvrir un ECN mais pas en approuver un ; l'ECN-311 est allé à l'ingénieur en chef à 10 h 40, et il l'a signé à 14 h 20 après avoir modifié une tolérance.

Ce que l'agent a fait dans la première heure n'était pas de décider trois choses. C'était de préparer trois décisions, sous la forme dans laquelle chaque propriétaire pouvait les prendre, et de faire la partie qui est du pur labeur : l'arithmétique de la nouvelle séquence, les dessins pour le devis, l'ébauche du changement. Les décisions sont prises par des personnes, le même jour, aux moments où elles les auraient prises de toute façon. La différence est qu'elles sont prises lundi au lieu de mercredi.

## L'arithmétique de trois semaines

La clause pénale est l'arithmétique la plus simple du livre, et elle vaut la peine d'être faite lentement parce qu'elle explique pourquoi les chefs de projet vieillissent.

Le contrat est de 9,4 millions d'euros. La clause dit 2 % de la valeur du contrat pour chaque semaine de retard, plafonné à 10 %. 2 % de 9,4 millions d'euros, c'est 188 000 €, et trois semaines, c'est 564 000 €. Le plafond est de 940 000 €, donc un retard de trois semaines est dans le plafond et il n'y a aucun soulagement là-dedans : le client prend l'argent et le fournisseur prend la perte.

Contre cela, le réordonnancement coûte 38 000 € en heures supplémentaires, parce que le travail sur l'établi doit être fait le soir pour garder les monteurs libres pour le cadre quand il arrive, et 11 000 € en fret accéléré, parce que deux composants achetés doivent être transportés par avion au lieu d'être expédiés. Cela fait 49 000 €, et cela rachète neuf jours de la date de test et les trois semaines de la date de livraison.

La seconde fonderie coûte 7 000 € de plus par cadre, et il y a quatre cadres dans la famille de machines, donc 28 000 € par machine, et cela élimine la condition qui a produit la crise. Que ce soit bon marché ou cher dépend de la fréquence à laquelle une fonderie craque une fonte de cinq tonnes, et la réponse chez Bertolini était une fois en dix-neuf ans, ce qui semble être jamais jusqu'à ce que vous soyez le projet où la fois est arrivée.

Et puis il y a le nombre qui n'apparaît jamais dans le contrat : la ligne du client. La machine remplit huit mille barquettes par heure, et l'usine en Bavière est un champ avec une dalle, et chaque semaine où la machine est en retard est une semaine où le lancement du client lui-même est décalé, et un lancement qui se décale coûte de l'argent qu'aucune clause pénale ne récupérera jamais. C'est pourquoi Wagner ne crie pas à propos des 564 000 €. Il ne protège pas la pénalité. Il protège une date qu'il a déjà promise à quelqu'un d'autre.

## Quatre millions de briques

Le dôme de Santa Maria del Fiore à Florence est le plus grand dôme en maçonnerie jamais construit, et il a été construit sans la chose que tout le monde supposait qu'un dôme nécessitait.

Filippo Brunelleschi l'a commencé en 1420 et l'a terminé en 1436, et il fait quarante-cinq mètres de large à la base et s'élève à une hauteur qu'aucun centrage, aucun échafaudage en bois, n'aurait pu atteindre depuis le sol de la cathédrale. La manière conventionnelle de construire un arc ou un dôme est de construire un cadre en bois en dessous, de poser la pierre sur le cadre, et d'enlever le cadre quand le mortier a pris. Pour le dôme de Florence, ce cadre aurait nécessité une forêt et une fortune, et Brunelleschi ne l'a pas construit. Il a construit le dôme en assises de pierre posées en motif de chevrons, chaque assise soutenant celle au-dessus et étant soutenue par celle en dessous, et il a construit deux coques, une intérieure et une extérieure, liées l'une à l'autre par des nervures, de sorte que l'ensemble était une chaîne de dépendances dans laquelle chaque élément était maintenu par les éléments autour de lui.

Quatre millions de briques, plus ou moins, et pas une d'entre elles n'aurait pu être posée dans le mauvais ordre. Le dôme est un projet, pas un produit : il a une chaîne critique, et la chaîne passe par les assises, et si une assise est en retard, tout le monde attend, parce que l'assise suivante n'a rien sur quoi se tenir.

Les hommes qui l'ont construit ont compris quelque chose que le diagramme de Gantt a redécouvert cinq siècles plus tard : dans un projet, la séquence est le produit. Vous ne pouvez pas paralléliser la pose d'une assise, mais vous pouvez paralléliser presque tout le reste, et l'art est de savoir lequel est lequel. Brunelleschi a passé des années avant que la première brique ne soit posée sur des modèles, des dessins et des discussions avec les gardiens de la cathédrale, et les discussions portaient sur la séquence, parce que la séquence était la seule chose qui pouvait échouer.

La machine 214 est un dôme avec un numéro de série. Le cadre est l'assise qui doit être là avant que la suivante ne puisse être posée, et les armoires électriques sont les pierres qui peuvent être taillées et préparées dans la cour pendant que l'assise attend. La différence est que Brunelleschi n'avait pas de téléphone, ni de fonderie à Brescia, et aucun moyen de savoir à neuf heures du matin que la fonte s'était déchirée, et aucun moyen de déplacer 340 heures de travail sur un établi dans la même heure. Il avait un modèle et une chaîne de dépendances et une vie, et il les a assez bien utilisés pour terminer.

Bertolini a un modèle aussi, et il est dans le cloud, et il connaît le gammes de fabrication, la marge, la clause pénale et le numéro de téléphone de l'ingénieur du client. Ce n'est pas la même chose que d'être Brunelleschi. C'est la même chose que d'avoir un très bon commis qui ne dort jamais, et dans une entreprise de projets, le commis est là où est l'argent.

Le test sur la 214 a lieu le 21 juin, et la machine expédie le 26 juin, et le lancement du client ne bouge pas. Dans le hall, la baie trois reste vide pendant encore trois semaines, puis elle ne l'est plus, et la grue revient un jeudi, et le cadre entre, et les monteurs font en neuf jours ce que le plan leur avait donné trois semaines pour faire, parce que le travail sur l'établi est déjà fait.

Certains ateliers fabriquent une machine par an. D'autres fabriquent tout une fois, en lots d'un, sur des machines déjà réservées, pour des clients qui en ont besoin vendredi.

Officine Valli, à Brescia, a quatorze travaux dans sa file d'attente et cinq machines, et à 10 h 20 un mardi matin, l'une d'elles perd sa broche.
