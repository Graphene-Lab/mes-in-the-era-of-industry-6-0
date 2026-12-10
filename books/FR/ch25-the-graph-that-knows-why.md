# Chapitre 25 --- Le graphique qui sait pourquoi

« Pourquoi le rebut a-t-il augmenté en mars ? »

La question est posée à huit heures et quart un mardi d'avril, dans la boîte vitrée à côté de la ligne de formage, par Ilaria Bianchi, qui dirige la qualité chez Vetreria Bosco depuis quatre ans et qui la pose d'une voix plate, celle d'une personne qui l'a déjà posée deux fois et a obtenu deux réponses différentes.

La première réponse est venue de la réunion d'équipe, et c'était le cullet. C'est toujours le cullet. Depuis que le transformateur de la vallée a commencé à envoyer plus de verre d'emballage et moins de verre plat, l'usine a appris à soupçonner la préparation de batch comme un homme au genou fragile soupçonne le temps. La deuxième réponse est venue de la maintenance, et c'étaient les moules, qui sont vieux, et dont tout le monde convient qu'ils devraient être remplacés, et qui ne seront pas remplacés cette année parce qu'un jeu coûte 34 000 €.

Bianchi ne croit ni l'un ni l'autre, et elle a une raison : le rebut n'a pas augmenté dans la préparation de batch. Il a augmenté sur une seule section.

Elle tape la question comme elle la dirait à un collègue, et la réponse met quarante secondes, et la plupart de ces secondes sont consacrées à montrer son raisonnement.

La marche se déroule ainsi. Rebut sur la section trois, en mars, par code de défaut. La plus forte augmentation n'est pas dans les pierres ou les cordons, qui sont des défauts de fusion, mais dans les checks et les cracks trouvés à la fin froide, en hausse de 1,3 point. Ces défauts sont attribués à l'article, et l'article est un verre à paroi mince de 2,8 millimètres d'épaisseur que l'usine fabrique depuis janvier. Le parcours de l'article le fait passer par la section trois et aucune autre section, parce que la section trois est la seule configurée pour la paroi mince. Le défaut commence le sept mars et est plat avant cela. Le six mars, il y a un bon de travail de maintenance sur la section trois : le circuit de refroidissement des moules a été nettoyé. Le bon de travail a été clôturé en quarante minutes avec la note *terminé, sans déviation*. Le circuit a un manomètre et pas de débitmètre, donc le seul enregistrement du débit est la position d'une vanne qu'un technicien a réglée au feeling après le nettoyage, et la position qu'il a réglée était inférieure de quatre pour cent à celle qu'elle avait depuis la mise en service de la section.

Trois candidats reviennent avec la réponse. L'événement de maintenance, avec une confiance de 0,58. Le lot de cullet, à 0,21, parce que le ratio a été maintenu à 39 tout le mois et que le graphique peut voir que les enregistrements de batch sont plats. Un nouvel opérateur à la fin froide dans la deuxième semaine, à 0,06, que le graphique signale comme une corrélation et refuse explicitement d'appeler une cause, parce que les défauts ne suivent pas ses équipes. Et un reste de 0,15 pour les causes que le graphique ne peut pas voir.

Bianchi le lit deux fois et puis fait la chose qui compte, qui n'est pas de l'accepter. Elle se rend à la section trois avec un débitmètre emprunté à l'atelier de maintenance, et elle mesure le circuit, et le débit est inférieur de quatre pour cent, et elle reste là un instant avec l'instrument dans la main, ressentant la satisfaction particulière d'une personne dont le soupçon a été confirmé par un nombre.

Le rebut en avril est de 1,9 pour cent. Personne dans l'usine ne se souvient de la réunion.

## La forme d'une relation

Un graphique n'est pas un graphique. Le mot est utilisé pour les deux, et la confusion coûte beaucoup d'argent aux usines, donc il vaut la peine d'être précis.

Un graphique est une image d'un nombre. Un graphique, au sens où ce chapitre l'entend, est un ensemble de choses et un ensemble de connexions entre elles : des nœuds et des arêtes. Les nœuds chez Vetreria Bosco sont les commandes, les articles, les batches, les matériaux, les machines, les sections, les moules, les personnes, les équipes, les défauts, les bons de travail, les documents et les clients. Les arêtes sont les relations : ce batch a été fabriqué sur cette section, à partir de ce lot de cullet, par cette équipe, sous cette révision de cette instruction de travail, et il a produit ces défauts, qui ont été trouvés par cet inspecteur à cette station.

Le MES possède déjà la plupart de ces faits, et c'est la partie qui surprend les gens qui n'en ont jamais ouvert un : les données n'ont jamais manqué. Ce qui manquait, c'était la capacité de passer d'un fait à un autre sans qu'un être humain porte le fil. Dans une base de données relationnelle, les faits sont dans des tables, et joindre trois tables est une requête que quelqu'un doit écrire. Dans un graphique, ils sont sous forme de relations, et les joindre est ce que fait la structure.

La hiérarchie que l'usine possède déjà, ISA-95, répond à une question différente. Elle vous dit où une chose appartient : cette section fait partie de cette ligne, qui fait partie de ce site, qui fait partie de cette entreprise. C'est un arbre, et un arbre est très bon pour la propriété et très mauvais pour la cause, parce que la cause ne respecte pas la propriété. Le défaut est sur la section, le circuit de refroidissement a été nettoyé sous un bon de travail, le bon de travail cite une procédure, la procédure a été révisée en 2019, la révision a changé la position recommandée de la vanne, et le technicien qui a fait le nettoyage avait été formé sur la révision de 2016. Chacune de ces choses appartient à une branche différente de l'arbre. Le graphique est la seule structure dans laquelle elles sont adjacentes.

![Diagram](../../assets/diagrams/d21-knowledge-graph.FR.svg)

La relation qui a porté la réponse chez Vetreria Bosco n'était pas celle qui était intéressante. C'était une simple arête entre un bon de travail et une section, avec une date, et la raison pour laquelle elle n'avait jamais été utilisée est que personne n'avait jamais eu besoin de poser une question qui traversait de la qualité à la maintenance et revenait en moins d'un jour. Le responsable qualité a demandé à la maintenance, la maintenance a demandé au technicien, le technicien s'est souvenu d'avoir nettoyé le circuit mais pas la vanne, et la réponse est morte dans le couloir entre deux départements distants de quarante mètres.

Un graphique est une mémoire des relations, et les relations sont là où vivent les causes. Cette phrase est tout l'argument technique, et tout le reste de ce chapitre en est une conséquence.

L'industrie a un deuxième nom pour la même idée, appliquée à la plomberie plutôt qu'à la question. Elle l'appelle un data fabric : une couche sémantique unique sur les systèmes qui existent déjà, de sorte que l'historien, le MES, le système de maintenance et l'ERP se présentent comme un seul ensemble de choses et un seul ensemble de relations, au lieu de quatre vocabulaires et d'un dossier d'exportations. Le fabric n'est pas un produit que l'on installe et que l'on oublie. C'est l'accord sur ce qu'une chose s'appelle, maintenu par quelqu'un, ce qui est le travail le moins glamour de l'usine et celui qui décide si tout cela fonctionne.

## Le processus qui n'a pas été écrit

La deuxième chose que le graphique détient est le processus tel qu'il est réellement exécuté, ce qui n'est pas le processus de la procédure.

C'est le travail que l'industrie appelle process intelligence, et il commence avec un journal d'événements : chaque scan, chaque signature, chaque démarrage et arrêt, avec un horodatage et une personne attachée. Le journal existe déjà, parce que le MES l'écrit, et personne ne le lit dans son ensemble, parce que le lire dans son ensemble produit un diagramme avec quatre cents boîtes qu'aucun être humain ne peut utiliser.

Quand l'agent a lu le journal chez Vetreria Bosco, il a découvert que le processus tel qu'exécuté a 38 pour cent de étapes de plus que le processus tel que documenté. Une partie de cela est du gaspillage : un double scan sur le palettiseur qu'un superviseur a introduit en 2020 pour attraper une erreur d'étiquetage et n'a jamais retiré ; une pesée manuelle à la fin froide qui duplique une lecture de balance ; une deuxième signature sur un document qui n'a pas exigé deux signatures depuis un audit en 2018.

Et une partie de cela est l'opposé du gaspillage. C'est la partie du processus qui porte la qualité, faite par des gens qui l'ont inventée parce que ça marchait, et écrite nulle part.

L'exemple le plus clair est l'inspecteur de la fin froide. La procédure dit : inspecter la première palette après chaque changement, échantillonner un verre sur cinquante, enregistrer le code de défaut. Ce que l'inspecteur fait réellement, et ce que le journal montre comme un petit détour dans la séquence de scans, est de parcourir la longueur du lehr une fois par heure et de taper le troisième rouleau avec une tige de laiton, en écoutant. Le rouleau est celui qui transporte les verres hors du tunnel de recuit, et quand son palier commence à faiblir, il ralentit de quelques tours par minute, et les verres commencent à se déformer d'une fraction de millimètre, et l'inspecteur l'entend deux jours avant que le jauge ne le voie. Il fait cela depuis onze ans. Cela n'apparaît dans aucune procédure. Quand il prendra sa retraite, cela disparaîtra, et l'usine ne saura pas ce qu'elle a perdu avant la première mauvaise semaine.

Une carte de processus qui ne ferait que supprimer le gaspillage aurait supprimé cette marche, parce qu'une marche sans scan à la fin ne ressemble à rien. Le graphique la garde, parce que le graphique enregistre ce qui s'est passé plutôt que ce qui aurait dû se passer, et la différence entre ces deux est là où vit la véritable connaissance d'une usine.

## La question en une phrase

Le troisième changement est le plus petit à décrire et le plus grand à vivre avec : l'usine a arrêté de demander des rapports et a commencé à poser des questions.

Avant, le rituel était mensuel. Quelqu'un au bureau lançait une requête, l'exportait, construisait un fichier, formatait un graphique, et le présentait à une réunion où les dix premières minutes étaient consacrées à établir ce que les nombres signifiaient et les vingt suivantes à discuter de s'ils étaient justes. Le rapport était une destination. Il était conçu une fois, pour une question que quelqu'un avait en 2019, et il continuait d'être produit chaque mois parce qu'il existait.

Maintenant, Bianchi pose une question en italien, dans la langue qu'elle utiliserait à la machine à café, et obtient une réponse avec sa marche attachée. Pas un tableau de bord : une page, avec trois phrases en haut, un graphique que la question requiert, et une liste de ce qui a été vérifié et trouvé sans importance. Si elle pose une question différente jeudi, elle obtient une page différente, et la page est jetée, parce que la page n'était jamais le but. Le but était la réponse, et la réponse était pour une personne, un jour, concernant une décision.

C'est ce que signifie dire qu'un tableau de bord est une sortie et non une destination. L'outil de business intelligence que l'usine possède déjà, Power BI, est toujours dans le bâtiment, et il est toujours utile, et c'est maintenant ce vers quoi l'agent écrit quand quelqu'un a besoin d'une vue qui sera regardée chaque matin pendant un mois. La différence est qui la construit. Une vue qui sera utilisée quarante fois par an vaut un après-midi du temps d'un analyste. Une vue qui sera utilisée une fois vaut quatre secondes, et quatre secondes est ce que cela coûte maintenant.

La page générée a une propriété que l'ancien rapport n'avait pas, et c'est la raison pour laquelle l'usine lui fait confiance : elle montre la question à laquelle elle a répondu. Si Bianchi demande pourquoi le rebut a augmenté en mars, la page dit *rebut, section trois, mars, contre février et contre le même article en janvier*, et si elle voulait autre chose, elle peut voir, sur la première ligne, qu'elle a demandé autre chose. Un rapport cache sa question. Une réponse générée ne peut pas, parce que la question est la seule chose qui l'a créée.

À dix-huit heures quarante le même mardi, le bureau des ventes pose sa propre question, et c'est le genre qui coûtait autrefois une journée. Un client à Vérone veut savoir si les douze mille verres commandés peuvent arriver une semaine plus tôt, parce qu'une ouverture d'hôtel a été déplacée. L'ancienne route est un appel téléphonique à l'usine, une marche jusqu'à la boîte vitrée, un regard sur le planning, un deuxième appel téléphonique, et une promesse faite sur la base de ce que le planificateur peut voir sur un seul écran. La nouvelle route est une phrase tapée dans une case, et la réponse revient en neuf secondes avec la marche attachée : la commande peut avancer de quatre jours, pas sept, parce que la course ambre du vingt-quatre est fixée par le changement de couleur, et la seule façon de gagner les trois autres jours est de diviser la livraison, ce que l'entrepôt du client n'acceptera pas parce qu'il a un seul quai.

Le responsable des ventes le lit, appelle le client, et dit quatre jours. Il ne sait pas comment l'usine le sait. Il n'en a pas besoin. Ce dont il a besoin, c'est que la réponse vienne avec une raison qu'il peut répéter au téléphone, et que cette raison soit la même que celle que l'usine donnerait si l'ingénieur du client rappelait dans une heure et posait une question plus difficile.

C'est le sens pratique de l'accès en langage naturel à une usine, et c'est bien plus ennuyeux que la phrase ne le suggère. Personne ne discute avec l'usine. Un homme pose une question qu'il a toujours posée, et obtient une réponse en secondes au lieu d'un jour, et la réponse n'est pas un paragraphe de prose mais une marche avec des nombres dessus.

## Deux cartes

L'idée qu'une relation peut être une preuve est plus ancienne que le logiciel d'un siècle et demi, et elle est arrivée deux fois dans la même décennie, dans deux villes, sous deux formes qui sont encore les deux formes de l'argument.

À Londres, à la fin de l'été 1854, une épidémie de choléra a tué plus de cinq cents personnes à Soho en dix jours. La théorie acceptée était le miasme : la maladie transportée par le mauvais air. John Snow, un médecin qui avait passé des années sur les propriétés anesthésiques de l'éther et du chloroforme, n'y croyait pas, et il a fait quelque chose qu'un graphique fait : il a dessiné les relations. Il a marqué les décès sur une carte des rues, et il a marqué les pompes, et les marques ont formé une forme. Les décès se regroupaient autour de la pompe de Broad Street, et ils s'amenuisaient à mesure que la distance augmentait, et là où ils ne s'amenuisaient pas, il y avait une raison. Les ouvriers de la brasserie de Broad Street étaient largement épargnés, et la brasserie avait son propre puits. L'hospice de Poland Street avait sa propre pompe, et ses pensionnaires mouraient à un taux plus faible. Une veuve à Hampstead est morte, et elle aimait le goût de l'eau de Broad Street et se la faisait apporter.

Snow n'a pas arrêté l'épidémie. La poignée de la pompe de Broad Street a été retirée le huit septembre, sur instruction du conseil de la paroisse, et à ce moment-là l'épidémie déclinait déjà, et le déclin a été revendiqué par les deux camps depuis lors. Ce que Snow a fait était différent et plus durable : il a rendu une relation visible, et il a fait payer un prix à l'explication concurrente. La théorie du miasme ne pouvait pas dire pourquoi la brasserie était épargnée. La théorie de l'eau le pouvait.

Sept ans plus tôt, à Vienne, Ignaz Semmelweis avait fait la même chose avec un tableau au lieu d'une carte. À l'hôpital général, la première clinique obstétrique, tenue par des étudiants en médecine qui venaient au service depuis la salle d'autopsie, avait un taux de mortalité par fièvre puerpérale plusieurs fois supérieur à celui de la deuxième clinique, tenue par des sages-femmes. Semmelweis a cherché la différence, et la différence n'était pas l'air, la surpopulation ou le climat, parce que ceux-ci étaient les mêmes des deux côtés du couloir. La différence était ce que les étudiants portaient sur leurs mains. En mai 1847, il leur a ordonné de se laver à la chaux chlorée, et la mortalité dans la première clinique est passée d'environ 18 pour cent en avril à environ 1 pour cent en août. Il a été ignoré, puis combattu, puis renvoyé, et il est mort dans un asile à quarante-sept ans.

Les deux hommes ont fait la même chose, et c'est la chose dont ce chapitre parle. Ils n'ont pas collecté plus de données. Ils ont connecté les données qu'ils avaient, le long d'une relation que personne n'avait pensé à dessiner : un décès à une rue, un décès à un service, un service à une pratique. La relation était la découverte.

## L'objection

L'objection est celle que tout statisticien dans la salle fera, et elle mérite d'être faite haut et fort.

Un graphique vous trouvera une histoire. Donnez-lui assez d'arêtes et assez de temps, et il connectera une hausse de rebut à un bon de maintenance, et aussi à la phase de la lune, et la connexion au bon de maintenance aura l'air tout aussi convaincante que la connexion à la lune, parce que les deux sont des lignes tracées entre deux points. L'usine agira alors sur l'histoire, et l'histoire sera fausse, et la fausseté sera plus difficile à déloger que l'ignorance, parce qu'elle aura un diagramme.

C'est l'argument le plus fort contre tout ce chapitre, et la réponse n'est pas que le graphique est prudent. La réponse est que le graphique est tenu de montrer quatre choses à chaque fois, et trois d'entre elles ne sont pas la réponse.

La première est la confiance, et ce n'est pas une décoration. Le 0,58 à côté de l'événement de maintenance est une déclaration sur la part de la variance que la relation explique, et il est calculé, et il est parfois faux, et il est toujours mieux qu'une phrase dans une réunion qui ne porte aucun nombre du tout.

La deuxième est les alternatives, classées, avec leurs propres confiances, de sorte que la personne qui lit peut voir que le cullet a été considéré et classé à 0,21 plutôt qu'ignoré. Une seule réponse est une affirmation. Une liste classée est un argument.

La troisième est le registre négatif : ce qui a été vérifié et trouvé sans importance. Humidité, lot de sable, lehr, jeu de moules, équipes du nouvel opérateur. Cette liste est la partie la plus précieuse de la page et la partie qu'un rapport humain ne contient jamais, parce qu'un rapport humain décrit ce que l'auteur croit et non ce que l'auteur a écarté.

La quatrième est l'exigence que toute cause se termine sur un nœud sur lequel quelqu'un peut agir. Une cause qui se termine sur « le marché » ou « le temps » n'est pas une découverte ; c'est un haussement d'épaules avec un graphique. L'événement de maintenance se termine sur une vanne, et une vanne peut être réglée, et une procédure peut être corrigée, et un débitmètre peut être acheté pour 1 400 €, ce que l'usine a fait en avril.

Cette quatrième propriété a un nom dans l'industrie, et ce nom est analytics prescriptif, qui est une phrase grandiose pour la phrase qui vient après *pourquoi*. Le diagnostic ne vaut rien en soi. Ce que l'usine a acheté en avril n'était pas la connaissance que le débit de refroidissement était bas ; c'était quatre actions avec un prix et un propriétaire, dans l'ordre où elles doivent être prises, et la dernière d'entre elles était un bon de commande qu'une personne a signé.

Il y a une limite, et il est honnête de la déclarer. Le graphique sait ce que l'usine a enregistré. À la frontière de l'entreprise, il devient aveugle : le four du transformateur de cullet, l'usine de lavage de la carrière de sable, l'entrepôt du client. Quand la cause vit là-bas, le graphique ne peut que dire que les variables propres de l'usine n'expliquent pas la variance, et un reste de 0,15 qui dit *pas ici* est une réponse utile, et ce n'est pas la même chose qu'une réponse.

## La marche

Les quarante secondes de Bianchi ont changé un réglage de vanne, une révision de procédure et un bon de commande, et le rebut de l'usine en avril était de 1,9 pour cent contre 3,4 en mars, ce qui, à 2 000 verres par heure, représente environ 250 000 verres par an qui ne sont plus fabriqués deux fois.

Mais le nombre n'est pas la raison pour laquelle j'ai consacré un chapitre à cela. La raison est la forme de la question. Depuis trente ans, l'usine sait répondre à *quoi*, *quand* et *combien*, et elle y répond avec une compétence que ce livre a passé beaucoup d'espace à admirer. *Pourquoi* était la question à laquelle elle ne pouvait pas répondre, parce que pourquoi n'est pas une colonne. C'est un chemin, et un chemin est fait de relations, et les relations étaient toujours là, dans onze systèmes, en attendant quelque chose qui pourrait les parcourir.

Ce que l'agent a ajouté n'était pas de l'intelligence au sens où les brochures l'entendent. C'était la patience de parcourir un chemin de onze arêtes, en quarante secondes, sans s'ennuyer à la quatrième arête, et la discipline de dire à quel point il était sûr lorsqu'il est arrivé.

Il y a une dernière chose que la marche a produite, et c'est la chose qui mène au chapitre suivant. Lorsque Bianchi a posé sa question, la réponse est arrivée sur un écran dans un bureau, à huit heures et quart, et elle l'a lue les deux mains libres, parce qu'elle ne tenait rien. L'homme qui aurait pu lui dire la même chose en onze secondes se tenait à la section trois avec une tige de laiton à la main, tapant le troisième rouleau du lehr, écoutant un palier, et il portait des gants.

Le graphique est invisible. L'opérateur doit le voir, les deux mains libres, debout devant la machine qu'il décrit.
