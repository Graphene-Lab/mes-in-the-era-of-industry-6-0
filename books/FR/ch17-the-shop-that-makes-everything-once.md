# Chapitre 17 --- L'atelier qui ne fait chaque chose qu'une fois

Le centre d'usinage cinq axes chez Officine Valli se met à chanter à 10 h 20 un mardi matin, puis il cesse de chanter.

Un centre d'usinage à dix-huit mille tours par minute émet un son que les hommes de l'atelier peuvent entendre à travers leurs casques antibruit, un aigulement pur et aigu qui se situe au-dessus du bruit du liquide de refroidissement, des compresseurs et des quatre autres machines. Gianni Boselli règle cette machine depuis onze ans, et il connaît cet aigulement comme un conducteur connaît le bruit de son propre moteur. À 10 h 19, il change : un frémissement, puis une rugosité, puis un cri qui dure environ une seconde et demie. Il appuie sur l'arrêt d'avance avant que la machine ne le fasse, et l'outil s'arrête dans la coupe, à mi-chemin d'une poche dans un bloc d'acier.

L'alarme sur l'écran indique une défaillance d'orientation de broche. Boselli ouvre la porte, et il y a une odeur d'isolant chaud et de graisse brûlée, qui est l'odeur d'un roulement qui vient de dire la vérité. La broche est le cœur d'une machine cinq axes, et ce n'est pas une pièce que l'on peut changer comme un foret. C'est une unité qui sort de la tête sur une palette, retourne chez un spécialiste, et revient à la maison quelques semaines plus tard, ou elle est échangée contre une unité reconditionnée si vous avez de la chance et que le distributeur en a une.

Paolo Valli est dans le bureau au-dessus de l'atelier lorsque la machine s'arrête, et il sait qu'elle s'est arrêtée parce que le bureau est plus silencieux. Il possède Officine Valli depuis vingt-deux ans, et l'atelier est composé de cinq machines, onze personnes, un magasin d'outils et une cour avec un chariot élévateur, et il fabrique des pièces pour les machines des autres : blocs hydrauliques, inserts de matrice, supports, carters, les pièces d'acier qui maintiennent d'autres pièces d'acier. Il y a quatorze travaux dans la file d'attente ce matin, et deux d'entre eux sont promis pour cette semaine.

Il descend les escaliers deux par deux, ce qu'à cinquante-six ans il ne devrait pas faire, et se tient devant la machine avec Boselli et regarde l'alarme.

« Roulement ? » dit-il.

« Roulement », dit Boselli.

« Combien de temps ? »

« Deux semaines si cela va à Milan. Cinq jours si le distributeur a une unité reconditionnée. »

« Et s'il n'en a pas ? »

« Alors deux semaines. »

Valli regarde le tableau de la file d'attente sur le mur, qui est un tableau blanc avec quatorze rangées de bandes magnétiques, et l'écran sur le bureau à côté, qui est le MES, et qui connaît les mêmes quatorze travaux d'une manière différente. Le tableau blanc dit ce que les hommes croient. L'écran dit ce que le système croit. Ce matin, pour une fois, ils sont d'accord : l'atelier a perdu sa seule machine cinq axes, et cinq des quatorze travaux ne peuvent pas être réalisés ailleurs.

## Quatorze travaux et cinq machines

L'atelier de sous-traitance est la plus ancienne forme de fabrication encore compétitive, et la moins comprise par l'industrie du logiciel.

La logique est simple. Quelqu'un a besoin de quarante pièces d'une chose, ou trois, ou une, et la chose n'est pas standard, et le volume ne justifie pas une ligne dédiée, et la tolérance est assez serrée pour qu'elle ne puisse pas être fabriquée par n'importe qui avec une perceuse et un bon œil. Alors le travail va à un atelier qui possède des machines à usage général et des personnes qualifiées, et l'atelier le fabrique, puis fabrique quelque chose de complètement différent, puis fabrique autre chose.

C'est toute l'activité, et tout ce qui est difficile en découle. Quatorze travaux dans la file d'attente signifient quatorze itinéraires différents. Le travail 4509 va de la scie à la fraiseuse trois axes, puis à la perceuse, à la rectifieuse, au contrôle qualité. Le travail 4512 va de la scie au cinq axes, puis à l'électroérosion fil, puis au contrôle qualité. Le travail 4518 a besoin du cinq axes deux fois, une fois pour chaque face, avec un changement de fixation entre les deux. Les mêmes cinq machines apparaissent dans presque chaque itinéraire, dans un ordre différent, avec un réglage différent, pour un client différent, à une tolérance différente.

La taxe sur tout cela est le réglage. Changer une machine d'un travail à un autre signifie changer le dispositif de fixation, les outils, le programme et les offsets, et cela prend entre quarante minutes et trois heures selon ce que les deux travaux ont en commun. Un atelier qui exécute quatorze travaux par semaine et règle chaque machine pour chaque travail passe un tiers de sa vie à régler. Un atelier qui regroupe les travaux par famille de fixation — tous les travaux qui maintiennent la pièce dans le même étau, tous les travaux qui utilisent le même tombereau — passe moins de temps. Le regroupement n'est pas un détail. C'est la différence entre un atelier qui gagne de l'argent et un atelier qui est occupé.

La deuxième difficulté est que le travail en cours n'est pas une ligne. C'est une dispersion. Il y a des paniers de pièces sur le sol, sur des étagères, sur l'établi près de la rectifieuse, dans la salle de contrôle, sur une palette près de la porte en attendant le camion du client. Une pièce peut être dans n'importe lequel de ces endroits, et le seul enregistrement de l'endroit où elle se trouve peut être une étiquette manuscrite, et l'étiquette peut être fausse. Dans une usine qui fabrique un seul produit, le WIP est un nombre. Dans un atelier de sous-traitance, le WIP est une géographie, et connaître la géographie est la majeure partie de la compétence de l'ordonnateur.

La troisième difficulté est celle que personne ne remarque jusqu'à ce qu'un client appelle. Chaque travail transporte un paquet : le dessin, le programme CN, le plan de contrôle, le certificat matière. Dans un atelier avec quatorze codes dans la file d'attente, la mauvaise révision sur la machine n'est pas une erreur de bureau ; c'est une pièce rebutée et une conversation. Et parce qu'un client peut demander, deux ans plus tard, quelle coulée d'acier est entrée dans les quarante pièces livrées en mars, l'atelier doit répondre au niveau du travail, et souvent du numéro de série. La plupart des ateliers de sous-traitance répondent à cette question à partir d'un dossier. Le dossier fonctionne jusqu'à ce que la personne qui le tenait prenne sa retraite.

La quatrième difficulté est que le client n'achète pas un produit. Le client achète une date. Un atelier qui dit oui à tout et livre en retard est un atelier qui n'aura plus de clients dans trois ans, et un atelier qui dit non trop souvent est un atelier qui n'aura plus de clients dans un an. Le devis est le moment où la capacité de l'atelier, son savoir-faire et son honnêteté se rencontrent, et il est généralement fait par une seule personne, au téléphone, en quatre minutes, de mémoire.

![Diagramme](../../assets/diagrams/d17-job-routing.FR.svg)

C'est pourquoi le MES traditionnel a plus de difficulté ici qu'ailleurs. Le MES a été conçu autour de l'idée qu'un produit a un itinéraire et que l'itinéraire se répète. Un atelier de sous-traitance a un itinéraire par travail, et l'itinéraire change quand le client change une dimension, et la même machine se comporte différemment sur différents codes parce que la matière est différente et le dispositif de fixation est différent et l'homme est différent. Un OEE moyen sur quatorze travaux n'est pas une mesure ; c'est une rumeur.

## La file d'attente

À 10 h 24, l'atelier sait trois choses.

La première est que la broche ira à Milan dans le fourgon de l'après-midi, et que le spécialiste appellera mercredi avec un diagnostic, et que le meilleur scénario est une unité reconditionnée en échange en cinq jours. La deuxième est que les travaux 4512 et 4518 sont promis respectivement pour vendredi et jeudi, et qu'ils semblent tous deux avoir besoin du cinq axes. La troisième est qu'il y a douze autres travaux, et que certains peuvent être déplacés et d'autres non, et que personne dans l'atelier n'a la totalité de l'image en tête à la fois, y compris Valli, qui fait cela depuis vingt-deux ans et est honnête sur les limites de sa mémoire.

Ce qui se passe ensuite se passe sur l'écran dans le bureau et sur le tableau blanc, puis sur le sol, puis au téléphone, et cela prend environ vingt minutes au total.

L'agent prend les quatorze travaux et les trie selon ce dont ils ont besoin. Neuf d'entre eux peuvent être fabriqués sur les machines trois axes, car leur tolérance est assez lâche et leur géométrie assez simple, et l'agent vérifie chacun par rapport à la capacité de la machine plutôt que par rapport à la description du travail, ce qui est la différence entre une promesse et une supposition. Cinq ne le peuvent pas : 4509, 4512, 4514, 4521 et 4523. Parmi ces cinq, deux sont assez petits pour être fabriqués à l'extérieur, chez un atelier partenaire à Vobarno qui a déjà fait du travail pour Valli, et un troisième, 4512, est promis pour vendredi et part avec eux, car le trois axes ne peut pas atteindre sa cinquième face sans un réglage qui prendrait plus de temps que l'attente. Il reste deux travaux à attendre pour la broche, et tous deux sont promis pour la semaine d'après.

Puis il fait la partie qu'aucun tableau blanc ne peut faire. Il regroupe les neuf travaux réacheminés par fixation, et constate que six réglages les couvriront au lieu de onze, car quatre des travaux maintiennent la pièce dans le même étau et deux autres partagent un tombereau. Six réglages au lieu de onze, c'est cinq fois quarante minutes, soit trois heures et vingt minutes de temps machine que l'atelier ne savait pas qu'il avait.

Puis il regarde les deux travaux promis. Le travail 4518, pour un client de Bologne, est l'un des neuf, mais il a besoin d'une modification de fixation avant de pouvoir fonctionner sur le trois axes, et l'agent place cette modification sur l'établi de Boselli pour onze heures et le travail sur la machine pour mercredi matin. Le travail 4512, pour Franco Zani à Lumezzane, ne peut pas être déplacé : c'est un bloc hydraulique avec cinq faces et un alésage qui doit être vrai à quatre centièmes. Il part donc à Vobarno avec les deux petits travaux, dans le fourgon à deux heures, et revient vendredi matin pour le contrôle.

À 10 h 26, l'agent appelle Zani. Il dit ce qu'il est dans la première phrase — le système de l'atelier, appelant sur instruction de Paolo, avec Paolo dans le bâtiment — parce que l'enveloppe l'exige, et parce qu'un client à qui l'on dit qui appelle est un client qui peut décider de s'en soucier ou non.

« Franco. Le cinq axes est en panne. La broche. »

« Combien de temps ? »

« Cinq jours, peut-être deux semaines. Votre bloc part pour Vobarno cet après-midi. Il revient vendredi matin, et je l'inspecterai moi-même, et il sera à votre porte vendredi après-midi. »

« Vendredi, c'est vendredi, quel que soit l'appelant. »

« Vendredi, c'est vendredi », dit l'agent, « et si ce n'est pas le cas, vous le saurez jeudi à midi, pas vendredi à quatre heures. »

Il y a une pause. Zani achète dans cet atelier depuis neuf ans, et il en a entendu des promesses auparavant, et il en a entendu tenir et il en a entendu briser.

« Envoyez-moi la confirmation par écrit », dit-il.

À 10 h 31, l'agent appelle Bologne, et les nouvelles y sont meilleures, car l'agent a vérifié que la modification de fixation fonctionnera, et le travail sera sur le trois axes mercredi matin et terminé jeudi. À 10 h 41, il fait un devis pour le travail 4520, une demande urgente arrivée par courriel à 9 h 50 pour un client de Modène qui veut trente pièces en dix jours, et le devis qu'il envoie dit quatorze jours, avec une note qui explique pourquoi : le cinq axes est en panne jusqu'au huit, et la pièce nécessite deux opérations sur celui-ci, et l'atelier ne promet pas une date qu'il ne peut pas tenir. Le client de Modène rappelle à 11 h 20 et accepte les quatorze jours, car une date qui est réelle vaut plus qu'une date qui est précoce.

## Ce que la file d'attente aurait dit

Un MES traditionnel aurait marqué la machine comme en panne, et il aurait eu raison de le faire.

À 10 h 21, le cinq axes serait passé à un statut appelé *en panne*, et chaque travail acheminé à travers lui serait passé à un statut appelé *retardé*, et la file d'attente se serait figée dans la forme qu'elle avait à 10 h 20. Le tableau aurait montré la cascade en rouge. Les deux travaux promis auraient montré comme à risque, et les douze autres auraient montré comme bloqués, et l'atelier aurait eu une image parfaite d'un problème et aucune image d'une solution.

Puis l'atelier aurait attendu Valli. Il serait monté de la machine, aurait regardé l'écran, et aurait commencé à replanifier à la main, ce qui signifie avec un crayon et le tableau blanc et un téléphone, et cela lui aurait pris la majeure partie de la journée. Il y serait arrivé. Il l'a déjà fait, et il est doué pour cela, et l'atelier a survécu vingt-deux ans grâce à sa capacité à faire exactement cela. Mais il l'aurait fait une fois, mardi, et le plan aurait été un instantané, et mercredi matin l'instantané aurait été de nouveau faux, parce que la rectifieuse serait tombée en panne ou un client aurait déplacé une date.

Et les deux travaux promis auraient probablement expédié en retard. Non pas parce que Valli n'aurait pas pu le résoudre, mais parce que la solution nécessitait trois choses qu'il ne pouvait pas faire à la fois : vérifier neuf travaux par rapport à la capacité des machines trois axes, trouver le regroupement des réglages, et passer deux appels téléphoniques avant que les clients ne commencent à l'appeler. Il aurait fait le premier, manqué de temps pour le second, et passé les appels à quatre heures de l'après-midi, moment auquel un client a déjà commencé à s'inquiéter.

Voici le journal.

```
10:20:41  5-axis: spindle orientation fault; axis stopped; 14 jobs in queue
10:21:10  at risk: 4512 (Lumezzane, Friday), 4518 (Bologne, Thursday)
10:21:52  action: 9 jobs re-routed to 3-axis after capability check
10:22:30  action: setups grouped by fixture; 6 setups instead of 11
10:23:15  outsource: 4512, 4509, 4514 to Vobarno; van at 14:00
10:26:40  call Zani, 3 min 10 s; Friday held; Bologne called at 10:31
10:41:02  quote 4520: 14 days, not 10; reason stated; accepted 11:20
```

Sept lignes. Les intéressantes sont la seconde et la dernière. La seconde est la liste de ce qui est à risque, qui est la seule partie du journal qu'un client verrait jamais, et la dernière est un refus, qui est la chose la plus difficile pour un système à écrire et la plus précieuse qu'il puisse produire.

L'objection vient de Valli lui-même, et il la fait avant de signer quoi que ce soit. Un système qui réachemine le travail, regroupe les réglages, envoie ses travaux chez un partenaire, et fait des devis à ses clients en son nom est un système qui dirige son atelier. Que lui reste-t-il ?

Ce qui lui reste est la partie qu'il fait réellement. Il décide, dans les cinq premières minutes, que la broche va à Milan et non chez le distributeur, parce que Milan est moins cher et qu'il peut vivre avec cinq jours. Il décide que Vobarno est acceptable pour 4512, parce qu'il connaît Contini depuis quinze ans et qu'il sait ce qui revient de cet atelier. Il décide que le devis de quatorze jours est la bonne réponse pour Modène, parce qu'il connaît le client et qu'il sait qu'un second retard lui coûterait le compte. L'agent fait l'arithmétique et passe les appels ; Valli prend les trois jugements que l'arithmétique ne peut pas prendre, et il les prend dans le temps qu'il faut pour descendre les escaliers.

La distinction est celle à laquelle ce livre revient sans cesse. Le système ne sait pas ce qu'un client vaut, ni quel partenaire est fiable, ni quand une date vaut plus qu'une réduction. Il connaît la file d'attente, la capacité des machines, les familles de réglages et les promesses qui ont été faites. C'est beaucoup, et ce n'est pas du jugement. C'est la matière première du jugement, livrée en vingt minutes au lieu d'une journée.

## L'arithmétique d'une broche

Une défaillance de broche est un petit événement avec une grosse facture, et la facture a trois lignes.

La première ligne est la machine. Un centre d'usinage cinq axes rapporte environ 180 € de l'heure en marge de contribution lorsqu'il coupe, et il ne coupera pas pendant six jours ouvrables, soit environ quatre-vingt-seize heures sur deux équipes, et cela fait 17 280 €. La plupart de cela n'est pas perdu, parce que la plupart du travail se déplace sur les autres machines, et les autres machines n'étaient pas pleines. Mais une partie est perdue, et la partie qui est perdue est celle que seule cette machine pouvait faire.

La deuxième ligne est le réacheminement. Neuf travaux sur les machines trois axes, regroupés en six réglages au lieu de onze, coûtent 1 900 € de plus en temps de réglage et en travail de fixation que le plan initial n'aurait coûté. Ces 1 900 € rachètent les deux travaux promis, qui auraient autrement été en retard, et deux travaux en retard chez Officine Valli coûtent environ 12 000 € en pénalités et en expéditions, ce que les clients facturent lorsqu'une ligne s'arrête parce qu'un bloc d'acier n'est pas là. L'atelier économise également les 9 600 € qu'il aurait dépensés en fret aérien et en heures supplémentaires pour récupérer les dates, donc le net du réacheminement est un gain d'environ 7 700 €, avant même de compter les clients qui ne sont pas partis.

La troisième ligne est la sous-traitance. Les trois travaux qui sont allés à Vobarno coûtent 2 400 € de plus que de les fabriquer en interne, et l'un d'eux est une commande de 34 000 € d'un client qui est avec l'atelier depuis neuf ans. Payer 2 400 € pour protéger une commande de 34 000 € n'est pas une décision qui nécessite une réunion. C'est une décision qui nécessite que quelqu'un la prenne avant deux heures, parce que le fourgon part à deux heures.

Ajoutez les trois lignes et l'événement coûte à l'atelier quelques milliers d'euros nets, contre une perte qui aurait été à cinq chiffres et deux clients. C'est l'arithmétique d'un atelier de sous-traitance un mauvais mardi, et c'est la raison pour laquelle le propriétaire a un tableau blanc : les chiffres sont assez petits pour être faits à la main et assez grands pour compter, et la seule ressource rare est l'heure dans laquelle ils doivent être faits.

## Une vallée de petites entreprises

L'atelier de sous-traitance n'est pas une relique. C'est la forme organisationnelle qui a rendu une partie de l'Italie riche, et la meilleure description en a été écrite par deux universitaires américains qui sont venus regarder l'Émilie-Romagne et sont rentrés chez eux avec une théorie.

En 1984, Michael Piore et Charles Sabel ont publié *The Second Industrial Divide*, et l'argument était que l'avenir de la fabrication n'était pas nécessairement la grande usine intégrée que Ford et Sloan avaient construite. Il y avait un autre modèle, visible dans les villes entre Bologne et Rimini, où une machine d'emballage n'était pas fabriquée par une seule entreprise mais par quarante : une entreprise qui la concevait, une entreprise qui coulait les châssis, une entreprise qui fabriquait les boîtes de vitesses, une entreprise qui faisait la tôlerie, une entreprise qui câblait les panneaux, une entreprise qui rectifiait les arbres, et un réseau de relations assez dense pour qu'un concepteur puisse porter un dessin à travers la ville et avoir un prototype en une semaine. Ils ont appelé cela la spécialisation flexible, et l'expression n'était pas un compliment à la petitesse. C'était une observation sur la coordination : de nombreuses petites entreprises, chacune avec une compétence étroite, coordonnées par le marché et l'habitude plutôt que par la hiérarchie, peuvent être plus rapides et plus adaptables qu'une seule grande entreprise qui possède tout.

La vallée de l'emballage autour de Bologne en est la preuve, et c'est pourquoi une entreprise comme Bertolini peut construire une machine en quatre-vingt-dix jours, et pourquoi un atelier comme Officine Valli peut exister : parce qu'il y a toujours quelqu'un dans un rayon de trente kilomètres qui peut rectifier un arbre, couler un châssis, câbler un armoire, ou prendre trois travaux un vendredi quand votre broche meurt. La densité est l'actif. Un atelier de sous-traitance dans un endroit sans autre atelier de sous-traitance est un atelier de sous-traitance sans options.

La même densité explique pourquoi le logiciel doit être différent. Dans une usine qui possède tout, un planning est un document interne. Dans un district, un planning est un ensemble de promesses faites à d'autres entreprises, et ces promesses sont faites par des personnes qui se connaissent depuis vingt ans et qui se souviendront, en mars, si vous avez appelé mardi. Lorsque l'agent a appelé Vobarno à 10 h 23 et a demandé si Contini pouvait prendre trois travaux, il faisait ce que Valli aurait fait, de la même voix, à la même heure, et la réponse est revenue en quatre minutes parce que la relation existait déjà. Le logiciel n'a pas créé la relation. Il l'a rendue utilisable à la vitesse à laquelle la crise est arrivée.

À quatre heures, le fourgon descend la colline avec trois travaux dessus, et Boselli commence la modification de fixation pour Bologne, et Valli se tient devant le tableau blanc avec un marqueur à la main et n'écrit rien, parce que le tableau est déjà juste. Le cinq axes repose sous une feuille de plastique avec sa tête ouverte, attendant une palette qui arrivera jeudi.

Un atelier de sous-traitance fabrique ce que le client demande, une à la fois, sur des machines qui sont réservées, pour des gens qui en ont besoin vendredi. Une ligne de fabrication à la commande configure une seule chose en mille variantes, sur une ligne qui tourne toute la journée, pour trois clients qui veulent chacun leur propre version et n'accepteront pas celle d'un autre.

Elmec, à Trévise, a 312 unités d'un contrôleur de puissance sur la ligne aujourd'hui, en quatre variantes, et un lot de connecteurs avec un codage erroné vient d'arriver à l'extrémité du kitting.
