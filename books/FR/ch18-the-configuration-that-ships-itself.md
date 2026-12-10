# Chapitre 18 --- La configuration qui s'expédie elle-même

La ligne d'Elmec tourne déjà à 6 h 55 un mercredi matin, et les quatre premières unités qui y sont ne sont pas le même produit.

Elles se ressemblent depuis la porte. Un contrôleur de puissance est une boîte grise de la taille d'une boîte à chaussures avec un bornier à une extrémité et un ventilateur à l'autre, et à six mètres personne ne peut les distinguer. De près, ce sont quatre choses différentes. L'unité un possède un module 48 volts et un connecteur codé pour le faisceau d'un client allemand. L'unité deux est la même carte avec un module 24 volts et un codage différent, pour un constructeur de machines à Vicence. L'unité trois a un boîtier encapsulé pour une application ferroviaire, c'est pourquoi elle met plus de temps à être construite et pourquoi elle ne peut pas être ouverte. L'unité quatre est une variante introduite en mars et qui sera retirée en septembre, parce que le produit du client dans lequel elle est intégrée a un cycle de vie de dix-huit mois et nous sommes dans la seconde moitié de celui-ci.

Nadia Corrà dirige les opérations chez Elmec, et à cette heure elle se tient à l'extrémité du kitting avec une impression de la séquence du jour et une tasse de café qu'elle ne finira pas. La séquence est le document le plus important de la ligne, plus important que toute instruction de travail, parce que la ligne est en modèle mixte et que l'ordre des unités détermine si elle coule ou si elle bute. L'unité ferroviaire prend quarante secondes de plus que l'allemande. Elle nécessite également un dispositif de test différent, et le changement de dispositif prend quatre-vingt-dix secondes. Si trois unités ferroviaires se suivent, la ligne est à sec à la station de test et le tampon se remplit à l'avant. Si elles sont espacées, les quatre-vingt-dix secondes sont absorbées par les unités autour d'elles et personne ne s'en aperçoit.

La séquence de la semaine est de 312 unités, quatre variantes, trois clients ; la tranche d'aujourd'hui est de 104, et elle a été construite par l'agent à 5 h 40 à partir du carnet de commandes et du stock de composants. Corrà la vérifie par rapport au plan de dispositifs sur le mur, la trouve correcte, et signe le haut de l'impression avec un stylo, ce qui est un rituel qu'elle conserve parce que le superviseur de ligne aime voir une signature sur papier même si la séquence est sur l'écran.

À 14 h 12, l'unité SN-8842 échoue au test final, et Elisa Marchetti, qui tient la station de test depuis quatre ans, met environ neuf secondes à comprendre pourquoi.

## Un produit, quatre produits

L'assemble-to-order est la forme de production que l'industrie électronique a inventée et exportée vers tout le reste, et sa logique mérite d'être énoncée clairement parce qu'elle est la logique de la plupart des biens dans une maison moderne.

L'entreprise ne construit pas sur la base d'un prévisionnel de produits finis, parce qu'un contrôleur terminé pour un client allemand ne vaut rien pour un client ferroviaire. Elle construit des modules en stock, et elle assemble l'unité terminée lorsque la commande arrive, à partir d'une configuration que le client a choisie. La configuration est une courte liste : tension, codage du connecteur, boîtier, enrobage, version du firmware, étiquette. Quatre variantes dans le carnet actuel, et le nombre pourrait être quarante si le service commercial avait son mot à dire, et la raison pour laquelle il est de quatre est que chaque variante coûte quelque chose en réglages, en dispositifs de test, en formation, et dans le risque qu'une unité reçoive la mauvaise.

La configuration vit dans l'ERP, sous forme d'options attachées à une ligne de commande. La ligne ne lit pas l'ERP. La ligne lit une instruction de travail, et l'instruction de travail doit être la configuration traduite en ce qu'une personne fait de ses mains : ce connecteur, ce couple, ce firmware, ce test, cette étiquette. La traduction est là où les usines de configure-to-order vivent ou meurent. Si l'instruction dit codage A et que le bac contient du codage B, l'unité sera construite correctement selon la mauvaise spécification, et elle passera tous les tests qui ne vérifient pas le codage, et elle échouera sur le faisceau du client, six semaines plus tard, d'une manière qui coûte un rappel.

![Diagram](../../assets/diagrams/d18-variant-config.FR.svg)

La deuxième chose qui rend cette forme de production différente est la généalogie. Dans une verrerie, la traçabilité au niveau du lot suffit. Dans un contrôleur, l'auditeur du client demandera quel module de puissance est entré dans le numéro de série 8842, et la réponse doit être un numéro de série, pas un lot, parce que les modules sont sérialisés par le fournisseur et le rappel du fournisseur, quand il vient, est spécifié en numéros de série. Ainsi, chaque unité porte un enregistrement : le numéro de série de la carte, le numéro de série du module, le lot du connecteur, la version du firmware, les résultats des tests, l'opérateur, la date. Cet enregistrement est la mémoire du produit, et c'est la seule chose qui se dresse entre un mauvais composant et un rappel de tout.

La troisième chose est le changement. Le produit vit dix-huit mois. Pendant ce temps, la carte passe par trois révisions, le firmware par cinq, le connecteur par deux, et le client change une étiquette deux fois. Chaque changement est un ECN, et chaque ECN a une effectivité : à partir de ce numéro de série, ou à partir de cette date, ou quand l'ancien stock est épuisé. La ligne doit construire l'ancienne version et la nouvelle version dans le même poste, parfois dans la même heure, et l'instruction sur l'écran doit être juste pour l'unité devant l'opérateur, pas pour l'unité qui était là il y a dix minutes.

La règle qualité fait partie de la configuration, qui est la partie que les dessins ne montrent jamais. La variante allemande est testée à 1 500 volts et inspectée pour le codage du connecteur. La variante ferroviaire reçoit le même test plus un balayage vibratoire et une vérification aux rayons X pour les vides dans l'encapsulation, à trois points par unité. La variante de Vicence saute la vibration et ajoute un burn-in de quatre heures, parce que la machine dans laquelle elle est intégrée chauffe. Une unité testée selon la mauvaise règle n'est pas une unité avec un défaut. C'est une unité avec une preuve manquante, et la preuve manquante est ce qu'un auditeur trouve six mois plus tard, sur un enregistrement qui dit que le test a été fait, parce que le test qui a été fait était le mauvais.

Et la quatrième chose est l'équilibre. Une ligne en modèle mixte est équilibrée à travers la séquence, pas à l'intérieur de l'unité. Cent quatre unités dans un poste de sept heures et demie, c'est une toutes les quatre minutes et vingt secondes, et c'est le takt. Mais les variantes ne coûtent pas le même nombre de secondes : l'unité ferroviaire prend quarante secondes de plus que l'allemande, et son changement de dispositif prend quatre-vingt-dix secondes de plus. Mettez trois unités ferroviaires à la suite et la ligne mange la marge des unités autour d'elles ; espacez-les et la moyenne tient. C'est un problème de planification, pas un problème d'étude du travail, et c'est la raison pour laquelle l'impression de la séquence chez Elmec a une signature dessus.

## Le mauvais codage

L'unité SN-8842 est une variante ferroviaire, et le faisceau ne s'emboîte pas. Marchetti pousse une fois, regarde le connecteur, et regarde encore, parce que le connecteur est de la mauvaise forme. Pas cassé : mauvais. Le codage sur le boîtier est une paire de crêtes moulées qui ne laissent entrer que le bon plug, et les crêtes sur cette unité sont à la position qui appartient à la variante allemande.

Elle retire l'unité du dispositif et la porte à l'extrémité du kitting, où la bobine de connecteurs est encore sur l'étagère avec son étiquette tournée vers l'extérieur. L'étiquette dit CN-5518, codage B, 312 pièces, reçue ce matin à 06 h 40. L'instruction de travail pour la variante ferroviaire dit codage A. Le bac sur l'étagère est à la position où vit le codage A, et il y est depuis 06 h 40, et il alimente la ligne depuis 07 h 10.

Corrà est à la station de test en quatre-vingt-dix secondes, parce que Marchetti l'a appelée sur la ligne interne et a dit quatre mots : « Mauvais codage. Toute la bobine. »

« Arrêtez la ligne », dit Corrà.

Le superviseur de ligne arrête la ligne. Le convoyeur continue quelques secondes avec rien dessus et puis s'arrête, et le bruit d'une ligne arrêtée dans une usine électronique est le bruit d'une douzaine de personnes qui respirent et d'un ventilateur.

« Où sont les expéditions ? »

« Deux sur le quai », dit le superviseur. « Vicence et l'allemande. La ferroviaire part vendredi. »

« Personne ne les touche. »

À 14 h 13, l'agent travaille déjà, et ce qu'il fait dans les vingt-cinq minutes suivantes est la raison pour laquelle ce chapitre existe.

La première chose est la trace. La bobine CN-5518 est arrivée à 06 h 40 et a été kittée à 06 h 55, et chaque unité qui a utilisé un connecteur de celle-ci, ou qui est kittée pour en utiliser un, est liée au lot par un enregistrement de généalogie qui est écrit au moment de l'assemblage et non au moment de l'expédition. L'agent parcourt le lien dans les deux sens : du lot aux unités, des unités aux commandes, des commandes aux clients, et des unités aux deux palettes sur le quai. Cela prend onze minutes, et cela produit une liste de 312 unités : 210 qui n'ont pas encore atteint la station d'assemblage et peuvent être re-kittées depuis le stock, 40 qui sont construites et peuvent être retravaillées, et 62 qui sont encapsulées dans le boîtier ferroviaire et ne peuvent pas être ouvertes sans les détruire.

La deuxième chose est l'arrêt. À 14 h 14, les deux expéditions sur le quai sont bloquées, et le système d'expédition refuse d'imprimer les bons de livraison, et un message va sur le téléphone du responsable d'entrepôt, parce qu'un blocage qui n'existe que dans une base de données est un blocage qu'un cariste peut défaire en étant serviable.

Renzo, qui dirige l'entrepôt, est à la porte du quai à 14 h 16 avec les bons de livraison à la main et une expression que Corrà a déjà vue, qui est l'expression d'un homme dont le camion est réservé pour seize heures et à qui on a dit que le camion ne part pas.

« Deux heures », dit-il. « Je peux les retenir deux heures. »

« Vous pouvez les retenir jusqu'à ce que la qualité les libère. »

« Et si la qualité est à déjeuner ? »

« Alors ils attendent que la qualité finisse son déjeuner. »

La troisième chose est la substitution. Il y a du stock du bon connecteur, lot CN-5502, assez pour 210 unités, et l'agent re-kitte la ligne à partir de celui-ci et re-séquence la journée de sorte que les unités déjà construites repassent par la station de test en premier, parce que le test est ce qui prouve la substitution, et la date du client dépend du test, pas de la construction.

La quatrième chose est le téléphone. Trois clients sont appelés entre 14 h 26 et 14 h 31, et aucun d'eux ne se fait raconter une histoire. Le client allemand est informé que deux palettes sont retenues, que les unités seront re-testées et expédiées vendredi au lieu de jeudi, et que la faute est un connecteur qui ne s'accouple pas avec leur faisceau, ce qui est la faute qu'ils auraient trouvée lors de leur inspection entrante. Le client de Vicence est informé de la même chose, avec une date. Le client ferroviaire est informé que 62 unités sont rebut et seront reconstruites, et que la date est décalée de quatre jours, et que la reconstruction est déjà sur la ligne.

La cinquième chose est le document. À 14 h 38, l'instruction de travail pour la variante ferroviaire passe à la révision D, avec le codage mis en évidence dans un encadré au lieu d'une ligne de texte, et le contrôle de réception des connecteurs gagne une étape : codage vérifié par rapport à l'instruction de travail à la réception, par photographie, avant que la bobine ne soit mise en rayon. Cette étape est celle qui aurait empêché tout l'après-midi, et c'est la seule partie de la réponse qui aura encore de l'importance dans un an.

## Ce que la trace aurait pris

Un MES traditionnel aurait détecté le défaut, et il l'aurait détecté au bon endroit.

À 14 h 12, l'unité défaillante aurait été enregistrée contre la station de test, avec un code de défaut, et l'unité serait allée dans une zone de quarantaine avec un tag rouge. Le MES aurait su que SN-8842 a échoué, et il aurait su le test qui a échoué, et il aurait produit un enregistrement de non-conformité avec le numéro de série et le code. C'est le comportement correct, et c'est le comportement pour lequel l'usine a payé.

Ce qu'il n'aurait pas su, c'est l'étendue. La question à 14 h 13 n'est pas *qu'est-ce qui ne va pas avec cette unité* ; c'est *quelles autres unités ont le même connecteur*, et cette question nécessite un lien d'un lot de composant à un numéro de série, et ce lien doit exister pour chaque unité, et il doit être interrogeable dans le sens du lot. Dans une usine où la généalogie vit dans le MES pour la carte et dans un tableur pour le connecteur et dans un autre tableur pour le boîtier, la question est répondue par trois personnes ouvrant trois fichiers et les faisant correspondre à la main, et la réponse arrive en trois jours, et à ce moment-là les palettes ont été expédiées.

Alors la séquence traditionnelle est celle-ci. La ligne s'arrête, le superviseur appelle l'entrepôt, l'entrepôt dit que les palettes sont parties à 14 h 05, le responsable qualité ouvre la procédure de rappel, et l'entreprise passe les trois jours suivants à reconstruire lesquelles des 312 unités ont le mauvais connecteur, tandis que les clients les installent. Le rappel coûte 28 000 € en frais de transport et avoirs, et il coûte quelque chose qui n'apparaît pas dans les comptes, qui est la phrase sur le tableau de bord fournisseur du client qui dit *confinement : trois jours*.

Voici le journal.

```
14:12:07  SN-8842 échoue au test final : connecteur ne s'emboîte pas, codage B, WI dit A
14:13:20  lot CN-5518, 312 pièces, reçu 06:40 ; position du bac A, étiquette B
14:14:30  action : les deux expéditions sont retenues ; bons de livraison bloqués à l'impression
14:24:10  généalogie close : 312 unités ; 210 à re-kitter, 40 retravail, 62 rebut
14:25:02  action : ligne re-kittée depuis CN-5502 ; retravail et reconstruction séquencés
14:26:40  appels : trois clients, 2 à 4 min chacun ; dates réétablies par écrit
14:38:15  WI-214 rev D émise ; QR-88 rev C ajoute vérification du codage à la réception
```

Sept lignes, et la troisième est celle qui a sauvé les 28 000 €. Le reste est ce qu'une bonne usine fait ; le blocage est ce qu'un bon système fait, parce que le blocage est la décision qui doit être prise dans les quatre minutes entre la découverte et le camion.

L'objection est celle qui vient de l'entrepôt, et elle est pratique. Un système qui peut bloquer un bon de livraison est un système qui peut arrêter le chiffre d'affaires de l'entreprise, et le responsable d'entrepôt est dans ce métier depuis vingt ans et a vu ce qui se passe quand un blocage logiciel est erroné : un camion reste à la porte, la ligne du client s'arrête, et personne ne trouve la personne qui peut lever le blocage.

La réponse est que le blocage n'est pas à l'agent de le lever, et ce n'est pas au responsable d'entrepôt de l'outrepasser. Il appartient au responsable qualité, dont le nom est sur la levée, et la levée est une signature, et la signature prend quatre-vingt-dix secondes parce que le responsable qualité est dans le bâtiment et a un téléphone. Le blocage est bon marché parce qu'il est réversible en quatre-vingt-dix secondes, et le rappel est coûteux parce qu'il n'est pas réversible du tout. Cette asymétrie est la même que dans l'usine par lots, dans une autre devise : une palette retenue coûte un jour, et un défaut expédié coûte un client.

## L'arithmétique de 312

L'arithmétique de l'après-midi est petite, ce qui est exactement pourquoi elle vaut la peine d'être faite, parce que les petits nombres sont ceux qu'une usine peut se permettre de bien gérer.

L'exposition est de 312 unités à 210 € chacune, soit 65 520 € de produit qui pourrait devoir être remplacé. C'est le nombre qui aurait été en jeu si la trace avait pris trois jours, et le nombre n'est pas la perte ; c'est la taille de la question.

La perte, en l'occurrence, est le retravail et le rebut. Quarante unités sont retravaillées à environ 55 € chacune, soit 2 200 €, et 62 unités sont rebutées au coût matière d'environ 90 € chacune, soit 5 580 €, sauf que le nombre de l'agent pour le rebut est de 3 100 €, parce que la plupart des 62 sont récupérées : le module, le dissipateur thermique et le boîtier sont retirés et retournent au stock, et seule la carte et le connecteur sont perdus. Ainsi, l'après-midi coûte à l'usine environ 5 300 € en retravail et rebut, plus les heures supplémentaires vendredi pour reconstruire les 62, ce qui est dans le budget de la semaine parce que la ligne devait tourner vendredi de toute façon.

Le contre-factuel est le rappel. Un rappel des unités expédiées coûte 28 000 € en frais de transport et avoirs, et c'est la version optimiste, car elle suppose que les clients n'ont pas encore installé les unités. S'ils l'ont fait, le nombre inclut un technicien, un arrêt de production chez le client, et le genre de conversation qui change une relation fournisseur.

Onze minutes de trace contre trois jours. Cinq mille euros contre vingt-huit. C'est l'arithmétique, et ce n'est pas l'arithmétique d'une décision héroïque. C'est l'arithmétique d'une requête qui a pu être répondue parce que les données avaient été conservées dans la bonne forme.

## Une machine avec options

L'idée qu'une usine puisse assembler un produit selon la configuration d'un client, à partir de modules standards, à un prix et à une vitesse qu'un produit sur mesure ne pourrait jamais égaler, est généralement datée d'un mardi d'août 1981.

Le 12 août 1981, IBM annonçait le Personal Computer, le modèle 5150. Ce n'était pas le premier ordinateur personnel et ce n'était pas le meilleur, mais c'était le premier qu'une grande entreprise soutenait, et il était construit d'une manière qui a changé la fabrication. La machine était une boîte standard avec un ensemble de slots, et le client choisissait la mémoire, les lecteurs de disque, l'écran et les cartes d'adaptateur, et l'usine assemblait la combinaison choisie à partir de modules fabriqués en volume. Les options étaient peu nombreuses selon les standards modernes, et l'idée était énorme : le produit était une plateforme, et la configuration était la commande.

Trois ans plus tard, en 1984, un étudiant au Texas créa une entreprise qui vendait des ordinateurs assemblés après l'arrivée de la commande, et le modèle se répandit jusqu'à devenir la manière par défaut d'acheter une machine. L'intuition de Dell n'était pas l'ordinateur. C'était la séquence : garder les modules, prendre la commande, construire l'unité, l'expédier, et laisser la configuration du client être le seul stock que vous portez. C'est la même intuition que celle d'Elmec, et elle a la même faiblesse, qui est qu'une usine qui construit après la commande n'a pas de tampon de produits finis derrière lequel se cacher quand un composant est mauvais. Le tampon est l'information.

Le contrôleur d'Elmec est un 5150 dans une boîte grise. Les modules sont standards, la configuration est la commande, et l'usine n'a pas d'entrepôt d'unités finies sur lequel se rabattre, parce qu'une unité finie pour le client allemand est une unité morte pour le client ferroviaire. Ce qu'elle a à la place, c'est une généalogie, une instruction de travail qui change avec le numéro de série, et une règle qualité différente pour chaque variante, parce que le test de la variante ferroviaire inclut une étape de vibration dont la variante allemande n'a pas besoin.

À 16 h 40, la ligne tourne à nouveau, et la séquence a été reconstruite autour des 210 unités re-kittées et des 40 qui sont repassées par la station de test. Corrà signe une deuxième impression, et Marchetti fait passer la première unité ferroviaire dans le dispositif, et le faisceau s'emboîte avec un clic que tout le monde dans la pièce entend. Les deux palettes sur le quai sont toujours là, et elles y seront jusqu'à vendredi, et le client allemand a la date par écrit.

L'électronique peut être retravaillée. Un connecteur se décolle d'une carte, une carte va dans un bac, une unité est reconstruite vendredi, et la perte est un nombre dans un rapport et une leçon dans une instruction de travail.

Une bouteille d'eau ne peut pas être retravaillée. Si quelque chose ne va pas à l'intérieur d'une bouteille scellée sur une palette dans un supermarché du Trentin, il n'y a pas de retravail, pas de substitution, et pas de vendredi. Il y a un rappel, une équipe de caméra, et un téléphone qui ne cesse de sonner.
