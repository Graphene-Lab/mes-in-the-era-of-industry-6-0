# Chapitre 15 --- Le lot qui ne peut être annulé

La salle des réacteurs d'Aurelia Farmaceutici est éclairée comme un bloc opératoire à 2 h 40 un jeudi matin et ne sent rien du tout, ce qui est le but recherché.

La salle comporte quatre réacteurs, et ils ne sont pas beaux. Le R-3 est un récipient revêtu de verre de quatre mètres de haut avec une enveloppe, un trou d'homme sur le dessus, un groupe de vannes à sa base, et un petit panneau sur un piédestal à côté qui affiche le numéro de lot, la température de l'enveloppe, la température du produit, la vitesse de l'agitateur, et une bande de courbes de tendance qui défilent de droite à gauche comme le moniteur d'un patient. Le sol est époxy, les murs sont lessivables jusqu'à une hauteur de deux mètres, et la lumière est blanche et uniforme et ne porte aucune ombre. La pièce est maintenue à une pression inférieure à celle du couloir, de sorte que l'air entre et que rien n'en sort. Il n'y a pas d'odeur parce que le récipient est fermé et que l'air est épuré, et l'absence d'odeur est la chose la plus chère du bâtiment.

Ilaria Conti est l'opératrice du R-3 ce soir-là. Elle travaille chez Aurelia depuis neuf ans et sur des réacteurs depuis six, et elle travaille comme travaillent les opérateurs expérimentés, ce qui signifie qu'elle lit la tendance plus que le chiffre. À 02 h 29, la tendance, qui était plate à 61,4 depuis quarante minutes, relève la tête, et le panneau émet une alarme à deux tons que tout le monde dans le bâtiment peut entendre à travers une porte fermée et que personne n'apprécie. Elle regarde le chiffre : 62,1 degrés. La limite supérieure dans le dossier maître de lot est de 62,0.

Le lot est AB-2417, 2 400 kilogrammes d'un intermédiaire qui deviendra un injectable, et il vaut 380 000 € en matériaux seuls, avant même que l'on compte le temps de réacteur ou les quatre semaines de programmation qui l'ont placé là. La plage validée pour l'étape est de 58 à 62 degrés, établie par trois campagnes de validation en 2021 et inscrite dans le dossier maître de lot dans un tableau encadré.

Conti fait ce que dit la procédure. Elle prend le téléphone sur le piédestal et appelle le chef d'équipe, qui s'appelle Tomasi, qui se trouve dans le bâtiment des utilités à deux cents mètres, parce que la boucle d'eau glacée fait du bruit depuis une semaine et que Tomasi y dort pour l'écouter. Le téléphone sonne six fois et ne donne rien. Elle rappelle, et à 02 h 40, à la sixième sonnerie du deuxième appel, il répond.

« R-3, huit dixièmes au-dessus, onze minutes », dit-elle.

« Tenez bon. J'arrive. »

« C'est déjà tenu », dit-elle, puis elle regarde le panneau correctement pour la première fois depuis 02 h 29, et voit que c'est vrai, et qu'elle n'a rien touché.

## La recette et le dossier

Une usine par lots ne fabrique pas des choses. Elle fabrique des quantités.

La distinction semble philosophique et est entièrement pratique. Dans une verrerie, un mauvais verre peut être retiré d'un convoyeur et jeté dans une benne, et la ligne continue de fonctionner. Dans un réacteur, le produit est 2 400 kilogrammes de liquide dans un récipient, et c'est une seule et même chose. Vous ne pouvez pas le trier. Vous ne pouvez pas sortir la partie qui était trop chaude. Si le matériau est mauvais, le matériau est mauvais, et les seules questions qui restent sont de savoir s'il peut être corrigé en revenant d'une étape, ou s'il doit être détruit, et ces deux questions coûtent de l'argent en quantités suffisamment importantes pour justifier une réunion.

Le document qui régit le lot est le dossier maître de lot : la recette écrite sous forme d'instructions et de paramètres critiques, avec les plages dans lesquelles chaque paramètre doit rester, les matériaux et leurs quantités, l'équipement, les points de prélèvement et les tests. Pour chaque lot, le maître est copié dans un dossier exécuté, et le dossier exécuté est rempli au fur et à mesure que le lot progresse : qui a ajouté quoi, quand, à quelle température, avec quel résultat. Dans une usine papier, ce dossier est un classeur qui suit le lot dans le bâtiment et est signé à chaque étape. Dans une usine comme Aurelia, il est électronique, et la version électronique a trois propriétés que la version papier n'avait jamais. Elle est contemporaine, parce que les valeurs proviennent des instruments plutôt que d'un stylo. Elle est complète, parce que rien ne peut être laissé en blanc. Et elle est immuable, parce qu'une fois une entrée signée, la seule façon de la modifier est d'ajouter une autre entrée qui dit ce qui a été changé et pourquoi, avec un nom et un horodatage attachés.

Cette dernière propriété est l'essentiel du 21 CFR Part 11, la réglementation américaine de 1997 qui dit ce qu'un enregistrement électronique doit être s'il doit tenir lieu de pièce signée. La règle ne concerne pas le logiciel. Elle concerne le tribunal : un auditeur, un inspecteur ou l'avocat d'un plaignant doit pouvoir regarder l'enregistrement et voir non seulement ce qui s'est passé mais qui a dit que c'était arrivé, quand, et si quelqu'un y a touché depuis. Un enregistrement qui peut être modifié silencieusement n'est pas un enregistrement. C'est un brouillon.

![Diagramme](../../assets/diagrams/d15-batch-states.FR.svg)

Le diagramme de la vie d'un lot est court et impitoyable. Un lot est en cours, puis il est soit terminé, soit retenu. Une retenue n'est pas une pause ; c'est un changement d'état qui retire le matériau du flux et le place quelque part où le processus ne peut pas l'atteindre. De la retenue, il passe en quarantaine, qui est à la fois un lieu physique et un statut, et de la quarantaine il passe en révision, où une personne ayant un titre décide s'il est libéré ou rejeté. La libération l'envoie vers l'étape suivante. Le rejet l'envoie à la destruction, avec un témoin et un certificat, parce qu'une usine pharmaceutique ne jette pas les choses en silence.

Entre « en cours » et « terminé », il n'y a aucune branche qui dit *probablement bon*. C'est le design, et c'est la raison pour laquelle l'industrie est lente, et c'est la raison pour laquelle l'industrie est digne de confiance.

## Onze minutes

Ce qui s'est passé sur l'écran pendant que Conti composait le numéro a pris quatre-vingt-dix secondes et a produit quatre choses.

La première était la retenue. À 02 h 29 min 14 s, le statut du lot est passé de « en cours » à « retenu », et la vanne de décharge à la base du R-3 a été verrouillée au niveau du contrôle, ce qui signifiait que même une commande manuelle depuis le panneau aurait été refusée. Le point de consigne de l'enveloppe a baissé de trois degrés en même temps. Le verrouillage est la partie qui importe. Un statut sur un écran est une étiquette ; une vanne verrouillée est un fait.

La deuxième était l'essai. Le système de gestion des informations de laboratoire de l'usine contient les résultats de chaque échantillon, et il y avait un échantillon en cours de AB-2417 prélevé à 01 h 50, avant l'excursion, qui était revenu à 98,9 % de pureté avec des impuretés à 0,11 %. Ce résultat n'était pas la preuve que le lot était bon, parce qu'il précédait les onze minutes. Mais c'était un antécédent solide, et cela changeait la question de *ce matériau est-il détruit* à *combien ont coûté onze minutes à huit dixièmes de degré*.

La troisième était la généalogie. Deux lots en amont alimentaient AB-2417 : le lot de principe actif API-3391 et le lot de solvant SOL-7720. Tous deux avaient été libérés, tous deux avaient des certificats, et tous deux étaient maintenant impliqués dans une enquête qui pourrait, dans le pire des cas, devoir remonter jusqu'à chaque lot ayant utilisé ces deux mêmes lots. L'agent a assemblé cette liste en moins d'une minute, ce qui est le genre de chose qui prend trois jours à un service qualité lorsque les liens vivent dans trois tableurs et que l'un d'eux est sur l'ordinateur portable de quelqu'un.

La quatrième était l'écart. Un écart est l'enregistrement formel d'un départ par rapport au dossier maître de lot, et il a un numéro, une description, une cause profonde, une évaluation de l'impact sur le produit et une disposition. À 02 h 30 min 40 s, l'agent a ouvert DEV-1187 et a écrit les quatre premières sections à partir des données dont il disposait : ce qui s'est passé, quand, pendant combien de temps, contre quelle limite, avec quels matériaux, avec quel essai. Il a laissé la cause profonde et la disposition vides, parce que ce sont des jugements, et il a laissé la ligne d'approbation vide, parce que c'est une signature.

Puis, à 03 h 20, il appelle Marco Rinaldi. Il attend jusqu'à trois heures vingt parce que le lot est retenu et verrouillé, le laboratoire n'ouvrira pas avant six heures, et un appel à deux heures et demie n'achèterait rien d'autre qu'un homme éveillé dans le noir.

Rinaldi est le responsable de l'assurance qualité, et il fait ce métier depuis vingt-six ans, et il répond au téléphone à 03 h 20 dans sa cuisine avec la lumière éteinte, parce qu'il a appris à prendre ces appels debout et à ne pas allumer la lumière avant de savoir à quel point c'est grave.

« Rinaldi. »

« Bonjour. Lot AB-2417 sur R-3, excursion de température. Huit dixièmes de degré au-dessus de la limite supérieure pendant onze minutes, de 02 h 29 à 02 h 40. Le lot est retenu et la vanne est verrouillée. L'essai en cours à 01 h 50 était de quatre-vingt-dix-huit virgule neuf. Les deux lots en amont sont API-3391 et SOL-7720, tous deux libérés. L'écart est ouvert sous DEV-1187. »

« Qui d'autre est au courant ? »

« Tomasi se rend dans la salle. Le directeur de l'usine n'a pas été appelé. Le lot n'est pas dans le séchoir, et il n'y sera pas. »

Rinaldi reste un moment dans sa cuisine sombre. La distinction que l'agent vient de faire — le lot n'est pas dans le séchoir, et il n'y sera pas — est la différence entre un événement et une catastrophe, et il l'entend.

« Que voulez-vous de moi ? »

« Une décision à sept heures quinze. La procédure validée permet un retraitement par la route RP-4, qui ramène le matériau à l'étape de cristallisation. L'alternative est la destruction. J'ai rédigé l'évaluation d'impact et j'ai besoin de votre signature, pas de votre avis à trois heures du matin. »

« Sept heures quinze », dit Rinaldi, et il raccroche, et ne se rendort pas.

## Ce que le dossier de lot aurait dit

Un MES traditionnel aurait enregistré l'excursion, et il l'aurait bien enregistrée.

À 02 h 29, il aurait écrit la température dans l'historien, signalé la limite et généré une alarme. À 02 h 29 min 30 s, il aurait produit un enregistrement de non-conformité avec le numéro de lot et le paramètre. Et puis, à 02 h 30, il aurait imprimé un formulaire d'écart — trois pages, au format de l'usine, avec le numéro de lot rempli et le reste en blanc — et il aurait laissé le lot exactement où il était : en cours.

C'est l'expression qui importe. En cours n'est pas une décision ; c'est l'absence d'une décision. Le matériau reste dans le récipient, le récipient reste occupé, et le lot garde sa place dans le flux tandis qu'un être humain décide ce qu'il est. Dans une usine avec quatre réacteurs et une campagne programmée au jour près, un lot qui reste en cours est un réacteur qui ne peut pas être utilisé, ce qui est un lot en aval qui ne peut pas démarrer, ce qui est une date client qui recule. Le lot n'est pas la seule chose en attente. L'usine l'est.

Alors le lot serait resté là. Conti aurait terminé son service à six heures et aurait écrit une note de passation. Tomasi serait arrivé, aurait regardé la tendance, aurait appelé le service qualité et aurait laissé un message. Quelqu'un du QA serait venu à huit heures, aurait lu le papier, aurait appelé le laboratoire pour l'essai, aurait découvert que l'essai datait d'avant l'excursion et en aurait demandé un autre, et le deuxième essai aurait été prélevé à neuf heures et serait revenu à onze heures. L'écart aurait été rédigé dans l'après-midi, à la main, de mémoire, par une personne reconstruisant onze minutes à partir d'une courbe de tendance et d'une note de service. Le lot en aval, qui était programmé pour le même réacteur à midi, aurait été reporté au lendemain, et la campagne aurait glissé d'un jour, et le client aurait été informé vendredi.

Rien de cela n'est de la négligence. Chaque étape est ce qu'une organisation prudente fait lorsqu'elle a un dossier et pas de moyens d'action. Le MES aurait parfaitement enregistré l'excursion, et l'enregistrement aurait été exactement ce que l'auditeur voulait voir, et il aurait été rédigé par une usine qui avait déjà perdu six heures et un jour de campagne.

Voici le journal, tel qu'il se présentait à sept heures quinze.

```
02:29:07  R-3 produit 62,1 C, limite 62,0 ; pente +0,07 C par min
02:29:14  AB-2417 en ATTENTE ; vanne de décharge verrouillée ; point de consigne de l'enveloppe -3 C
02:29:31  LIMS essai 01:50 98,9 pour cent ; impuretés 0,11 pour cent
02:30:02  généalogie : API-3391 et SOL-7720, tous deux libérés ; liste ascendante construite
02:30:40  DEV-1187 ouvert ; évaluation d'impact rédigée ; cause profonde laissée en blanc
02:40:12  pic 62,8 C, tournant ; 11 min au-dessus de la limite ; aucun démarrage en aval
03:20:05  appel au QA Rinaldi, 4 min 10 s ; décision fixée à 07:15
```

Sept lignes, et six d'entre elles ont été écrites avant qu'un être humain ait fini de composer le numéro. La septième est l'appel, et l'approbation qui a suivi à 07 h 15 n'est pas dans le journal du tout, parce que le journal enregistre ce que l'agent a fait, et la signature est ce que l'homme a fait.

L'objection est celle que tout responsable qualité soulève, et c'est la bonne objection. Un système qui retient un lot est un système qui a décidé que le lot est suspect, et s'il a tort, il a arrêté un lot de 380 000 € pour une fausse alarme, et dans une usine avec quatre réacteurs une fausse alarme n'est pas gratuite. Et si le thermocouple dérivait ? Et si l'excursion était un artefact de l'instrument, et que l'agent vient de mettre en quarantaine un lot parfaitement bon et de coûter une journée à l'entreprise ?

La réponse est dans la deuxième ligne et la troisième. La retenue est réversible, et elle est inversée par une personne avec une signature, et l'essai est ce qui dit à la personne si elle doit l'inverser. L'asymétrie est l'argument : une retenue qui n'aurait pas dû arriver coûte des heures, et un lot qui aurait dû être retenu et ne l'a pas été coûte un rappel. Une usine qui se trompe dans le sens de la prudence perd du temps. Une usine qui se trompe dans l'autre sens perd l'entreprise. Tout système qui décide dans l'incertitude doit être construit pour échouer dans la direction bon marché, et c'est une phrase qui appartient à l'enveloppe, pas au code.

L'agent ne savait pas ce qu'était la molécule. Il connaissait une limite, une durée, un essai, deux numéros de lot, et une route validée appelée RP-4, et il a agi à l'intérieur d'une enveloppe écrite : il peut retenir un lot et verrouiller une vanne sans demander, parce qu'une retenue est réversible ; il ne peut pas libérer un lot, signer un écart, ou autoriser un retraitement, parce que ce sont des choses irréversibles ou ce sont le nom de quelqu'un. Entre les deux, il peut rédiger. Rédiger est le travail qui consomme les six heures, et rédiger est la partie qui n'a pas de signature.

## L'arithmétique d'une retenue

Une retenue coûte de l'argent en deux devises, et l'usine ressent la deuxième davantage.

La première est l'occupation. Un réacteur chez Aurelia coûte environ 9 000 € par heure à maintenir occupé, quand on compte les utilités, la main-d'œuvre, le temps de laboratoire, l'amortissement et le programme qu'il déplace. La retenue sur AB-2417 a duré quatre heures et quarante-six minutes, de 02 h 29 à 07 h 15, soit 42 900 €. Le chemin traditionnel, six heures et un jour de campagne, est de plus de 54 000 € avant même que l'on compte le lot en aval qui a bougé.

La deuxième devise est le lot lui-même. Le retraitement de 2 400 kilogrammes par la route RP-4 coûte 22 000 €, principalement en solvant, énergie et deuxième passage par cristallisation. La destruction du lot coûte 380 000 €, ce qui est le matériau, et le temps de réacteur, et les quatre semaines de programmation, et l'allocation client qui doit être renégociée. L'écart entre ces deux nombres est de 358 000 €, et c'est la raison pour laquelle la procédure validée existe : quelqu'un, il y a des années, a mené les études qui ont prouvé que le matériau pouvait revenir d'une étape et ressortir correct, et a écrit la route, et la route est maintenant un document qu'une usine peut utiliser à trois heures du matin.

Et puis il y a le nombre qui rend la retenue bon marché. Si AB-2417 avait avancé, et était entré dans le séchoir, et dans des flacons, et dans un envoi, et si l'excursion avait été découverte lors du prochain audit au lieu de 02 h 40, le rappel du produit fini aurait dépassé 4 millions d'euros. Pas le lot : le produit fabriqué à partir du lot, dans chaque entrepôt et chaque pharmacie d'hôpital qui l'avait reçu, plus l'enquête, plus l'avis au régulateur, plus la phrase dans le prochain rapport d'inspection qui dit que les propres dossiers de l'entreprise montraient une excursion sur laquelle elle n'avait pas agi.

Quatre millions contre quarante-trois mille. C'est toute l'arithmétique de ce chapitre, et ce n'est pas serré.

## La mémoire d'un désastre

Le dossier de lot est un document ennuyeux, et il est ennuyeux exprès, et la raison est une bouteille d'élixir vendue aux États-Unis en 1937.

L'élixir était le sulfanilamide, un médicament disponible en comprimés et en poudre, dissous dans du diéthylène glycol pour pouvoir être vendu comme un liquide agréable pour les enfants. Le diéthylène glycol est un solvant, et c'est aussi un poison, et l'entreprise qui fabriquait l'élixir, une petite firme du Tennessee, l'a testé pour le goût, l'apparence et le parfum. Elle ne l'a pas testé pour la toxicité, parce qu'en 1937 la loi ne l'exigeait pas. Au moment où les bouteilles ont été récupérées, 107 personnes étaient mortes, dont beaucoup d'enfants, et la réaction publique a produit le Federal Food, Drug, and Cosmetic Act de 1938, qui exigeait qu'un fabricant prouve qu'un médicament est sûr avant de le vendre, et qui donnait aux inspecteurs le droit d'entrer dans une usine et de regarder les registres.

Vingt-quatre ans plus tard, la leçon a été enseignée une seconde fois, sur un ton différent. Le thalidomide avait été vendu en Europe à partir de la fin des années 1950 comme sédatif et comme traitement contre les nausées matinales, et il a causé de graves malformations congénitales chez des milliers d'enfants. Les États-Unis ont été épargnés par le pire, en grande partie parce qu'une agente médicale de la Food and Drug Administration, Frances Kelsey, a continué à demander plus de données au fabricant et n'a pas approuvé la demande. En 1961, le médicament a été retiré en Allemagne, et en 1962 le Congrès américain a adopté l'amendement Kefauver-Harris, qui exigeait une preuve d'efficacité ainsi que de sécurité, et le consentement éclairé des patients dans les essais cliniques.

La réglementation, dans cette industrie, est la mémoire d'un désastre. Le dossier maître de lot, l'écart, la retenue, la signature avec un nom et un horodatage, la règle selon laquelle un enregistrement ne peut être modifié sans laisser de trace de la modification : rien de cela n'existe parce que quelqu'un dans un comité aimait la documentation. Cela existe parce que cent sept personnes sont mortes d'un solvant qui avait bon goût, et parce qu'un sédatif qui a passé tous les tests que son époque savait faire a endommagé des enfants qui n'étaient pas encore nés lorsqu'il a été approuvé.

L'usine de Latina fonctionne sur cette mémoire. La plage validée de 58 à 62 degrés n'est pas une préférence ; c'est le résumé d'études qui ont établi où la molécule est stable et où elle commence à se dégrader, et la bande est étroite parce que les études étaient honnêtes sur les limites. Les onze minutes comptent parce que le registre de celles-ci survivra à tout le monde dans le bâtiment, et parce que la question qu'un inspecteur pose n'est pas *avez-vous eu une excursion* — chaque usine a des excursions — mais *qu'avez-vous fait quand vous en avez eu une, et qui a décidé, et où est le papier*.

À 07 h 15, Rinaldi était assis à son bureau avec le brouillon à l'écran. Il a lu l'évaluation d'impact deux fois, a changé une phrase sur l'intervalle d'échantillonnage, et a signé. La signature est électronique, avec un nom, un rôle, un horodatage et un hachage, et c'est la seule chose de toute la nuit que la loi considère comme une décision. Tout ce qui l'a précédé était de la préparation. L'agent avait fait la préparation en quatre heures et quarante-six minutes, dont la plupart dans les quatre-vingt-dix premières secondes, et l'homme avait pris la décision en onze minutes, ce qui est la bonne division du travail et celle que l'industrie essaie d'atteindre depuis trente ans sans jamais tout à fait le dire.

Le lot est retourné à la cristallisation à 09 h 00. Le lot en aval qui avait été programmé pour midi a pris le réacteur à neuf heures, ce qui signifie que la campagne n'a pas glissé, ce qui signifie que le client en Allemagne n'a rien entendu de tout cela. L'écart a été clos onze jours plus tard avec une cause profonde qui n'avait rien à voir avec le réacteur : une vanne de chemise encrassée qui avait été lente à moduler depuis la fenêtre de maintenance de mars, et qu'un technicien a trouvée parce que la tendance avait une épaule, et parce que l'agent avait noté l'épaule.

Un lot se mesure en kilogrammes, et un mauvais lot est un poids que vous retraiterez ou détruirez. Une machine se mesure en mois : un contrat, une date de livraison, une clause de pénalité, et un client qui attend quelque chose qui n'a jamais été construit auparavant.

À quatre cents kilomètres au nord de Latina, à Bologne, une entreprise appelée Bertolini Impianti construit une machine de conditionnement pour 9,4 millions d'euros, et elle a quatre-vingt-dix jours pour le faire, et une fonderie à Modène est sur le point d'être en retard.
