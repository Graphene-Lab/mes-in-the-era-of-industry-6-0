# Chapitre 29 --- Comment une usine devient une usine dirigée par des agents

La première semaine ne coûte rien, et c'est la chose la plus importante à son sujet.

Nous sommes le huit janvier, dix heures moins dix le matin, et deux ingénieurs se tiennent sur le parking de Vetreria Bosco avec un carnet de notes en papier entre eux. Aucun logiciel n'a été installé. Aucun serveur n'a été commandé. Le cloud privé qui contiendra les données n'existe pas encore, et l'outil qui lira l'usine n'existe pas encore, et l'agent qui décidera n'existe pas encore, et rien de tout cela n'est un problème, car la première semaine ne concerne aucun d'entre eux.

Le carnet a quatre colonnes, tracées à la main à la règle : l'heure, la décision, qui l'a prise, et combien de temps s'est écoulé entre le moment où l'information était disponible et le moment où quelqu'un a agi. La quatrième colonne est celle qui restera vide pendant la majeure partie de la semaine, car personne dans l'usine ne connaît la réponse et personne ne l'a jamais demandé.

Les deux ingénieurs sont Tommaso Rea, que ce livre a déjà rencontré, et une jeune femme de l'intégrateur de systèmes de Bergame nommée Federica Nava. On leur a dit de suivre l'usine et d'écrire ce qu'ils voient, et de ne rien expliquer à personne, et de ne rien suggérer, et d'être dans le bâtiment pour le changement de poste à six heures du matin, le changement de poste à deux heures de l'après-midi et le changement de poste à dix heures du soir.

Vendredi, ils ont 214 décisions.

Soixante et une d'entre elles sont la même décision, prise soixante et une fois : le ratio de cullet pour la prochaine fournée, qui est nominalement de 38 pour cent, que la maison de lots ajuste à l'œil et par habitude, et pour laquelle personne n'a jamais écrit de règle parce que tout le monde sait. Dix-neuf des 214 n'ont aucune règle du tout, même pas une habitude : elles sont prises à chaque fois par celui qui se trouve là, et la même personne les prend différemment un mardi et un vendredi. Quarante-quatre d'entre elles sont prises par des personnes qui n'ont pas l'autorité de les prendre et sont prises quand même, parce que la personne qui a l'autorité est chez elle.

Et onze d'entre elles ne sont pas des décisions du tout. Ce sont l'absence de décision : un nombre qui était connu, une question qui n'a jamais été posée, une action que tout le monde supposait que quelqu'un d'autre avait prise. Les ingénieurs les ont écrites dans le carnet avec un trait dans la troisième colonne, et ce trait est la raison pour laquelle le projet a été approuvé.

![Diagram](../../assets/diagrams/d23-ninety-days.FR.svg)

## La semaine qui n'installe rien

L'étude est la partie des quatre-vingt-dix jours que tout le monde veut sauter, et c'est la seule partie qui ne peut pas être sautée, car tout ce qui suit en est une conséquence.

La méthode n'est pas compliquée. Vous suivez l'usine. Vous vous tenez à l'extrémité froide pendant un poste et vous écrivez chaque fois que quelqu'un fait un choix qui change ce qui se passe ensuite. Vous le faites sur trois postes, parce que le poste de nuit prend des décisions différentes du poste de jour et que la différence n'est dans aucune procédure. Vous posez, pour chacune, trois questions : quelle information vous fallait-il, quand l'aviez-vous, et qu'aurait-il coûté si vous aviez eu tort.

À la fin de la semaine, vous avez une liste, et la liste est le projet. Pas un document de spécifications, qui est une liste de ce que quelqu'un voudrait, mais un inventaire des décisions, qui est une liste de ce que l'usine fait réellement. Les deux documents ne sont jamais les mêmes, et l'écart entre eux est là où la plupart des logiciels d'usine ont échoué pendant trente ans : le document de spécifications décrit l'usine que l'acheteur imagine, et l'inventaire décrit l'usine qui tourne.

L'inventaire de Vetreria Bosco avait trois types d'entrée, et les trois types correspondent aux trois choses qu'un agent peut recevoir.

Le premier type est une décision avec une règle déjà connue et simplement non écrite. Le ratio de cullet en est un. La règle existe dans la tête du contremaître de la maison de lots, elle est juste la plupart du temps, et elle n'a jamais été écrite parce que l'écrire signifierait la défendre. Ces décisions sont les moins chères à transférer, car l'usine est déjà d'accord sur la réponse ; elle n'a juste jamais enregistré l'accord.

Le deuxième type est une décision avec une règle écrite et fausse. La séquence de changement de série en est une : la procédure dit que le jeu de moules est prêt quand il sort du magasin, et les hommes qui font le changement de série savent qu'un jeu qui a passé la nuit au magasin a besoin de vingt minutes dans le four de préchauffage avant de pouvoir être utilisé, et la procédure n'a jamais mentionné le four parce que le four a été installé en 2011 et la procédure a été écrite en 2004. Une règle écrite et fausse est plus dangereuse qu'une règle non écrite, parce qu'elle a de l'autorité.

Le troisième type est une décision sans aucune règle, prise par une personne, bien ou mal, et c'est là que réside le véritable jugement de l'usine. Ce sont les dernières à être transférées, et certaines ne devraient jamais l'être.

La semaine coûte environ 9 000 €, principalement en temps de deux personnes, et elle produit un document de onze pages que l'usine utilisera pendant trois ans. C'est le meilleur retour sur investissement de tout le programme et c'est la partie qu'un fournisseur essaiera de compresser en deux jours d'ateliers, parce qu'un fournisseur est payé pour le logiciel et que l'étude n'est pas un logiciel.

## Une page

La deuxième semaine produit l'outil, et l'outil est plus petit que quiconque ne s'y attend.

Les données de l'usine sont déjà là, dans un historien, dans le MES, dans le système de maintenance, dans l'ERP, et le travail de l'outil n'est pas de les collecter. Le travail de l'outil est d'exposer les vingt ou environ choses que l'agent doit connaître et les six choses qu'il est autorisé à faire, dans le langage propre de l'usine, avec les noms propres de l'usine. La liste des capacités est un portefeuille, pas une liste de contrôle : l'usine sélectionne les vingt qui portent sa forme de production et laisse le reste sur l'étagère, et la sélection est la stratégie.

Les vingt choses sont ennuyeuses : le taux de tirage, les températures des zones, le ratio de cullet de la fournée en cours, l'article sur la ligne, les temps de cycle des postes, le plan de changement de série pour les douze prochaines heures, les jeux de moules et leur état de préchauffage, les ordres de maintenance ouverts sur la ligne, le technicien d'astreinte, les dates clients pour les commandes de la semaine prochaine. Les six choses sont celles qui comptent, et elles sont écrites sur une page, et la page est l'enveloppe.

Les trois premières décisions que l'agent est autorisé à prendre sont sur cette page, et ce sont les trois que l'étude a trouvées bon marché, fréquentes et réversibles.

La première est le maintien du taux de tirage. L'agent peut réduire le taux de tirage de huit pour cent maximum pendant quinze minutes maximum quand une zone dérive, et il ne peut pas toucher à un brûleur, et il ne peut pas le faire plus de deux fois par heure sans une personne. La deuxième est le changement de série. L'agent peut décaler un changement de série de quatre heures maximum, dans un sens ou dans l'autre, si le déplacement récupère du temps de ligne et ne casse pas une date client. La troisième est le technicien. L'agent peut appeler le technicien d'astreinte et autoriser jusqu'à 2 000 € de travail, et il doit laisser un message avec un nom et une heure si l'appel n'est pas répondu.

Trois décisions, une page, et un paragraphe en bas qui dit ce que l'agent ne doit jamais faire, qui est plus long que le reste de la page. Pas de gestion des brûleurs. Pas d'interverrouillage de sécurité. Pas de changement à une recette validée. Pas d'expédition. Pas de promesse client au-delà de la date déjà dans l'ERP. Pas d'argent au-delà de 2 000 €. Pas d'action sur un lot qui n'a pas été mesuré par deux instruments, ce qui est la clause qui est venue plus tard, en mai, et à laquelle ce chapitre reviendra.

La page est signée par Ferrero, par le propriétaire, et par les chefs d'équipe, et elle est affichée dans la boîte vitrée, et c'est le seul document du projet que quiconque sur le sol lit jamais. Ce n'est pas une critique des autres documents. C'est une règle de conception : si l'enveloppe ne tient pas sur une page, ce n'est pas une enveloppe, c'est une politique, et une politique est quelque chose auquel les gens acquiescent.

## Ombre

La troisième semaine est celle qui change les esprits, et elle les change en ne faisant rien.

Le mode ombre est simple à décrire et difficile à vivre. L'agent reçoit tout, décide tout ce qu'il est autorisé à décider, et écrit ce qu'il aurait fait. Un être humain fait ensuite le travail comme d'habitude, sans regarder la réponse de l'agent jusqu'à la fin du poste. À la fin du poste, les deux sont comparés.

Pendant trois semaines, rien de ce que l'agent décide n'a d'effet. L'usine tourne exactement comme avant. Et chaque soir, à dix heures et demie, Rea, Nava et Gatti s'assoient dans la boîte vitrée et lisent deux colonnes : ce que l'usine a fait, et ce que l'agent aurait fait.

La première semaine produit 96 décisions et 88 accords. Les huit désaccords sont le document pour lequel le projet sera rappelé, et le plus précieux d'entre eux est le neuvième jour.

L'agent a proposé de déplacer le changement de série du jeudi de deux heures de l'après-midi à onze heures et demie, pour récupérer les quarante minutes perdues à cause d'une dérive le mercredi soir. Il avait raison sur le calendrier : le déplacement a récupéré le temps et n'a pas cassé une date client, et l'arithmétique était nette. Il avait tort sur les moules. Le jeu pour l'article entrant était sorti du magasin à neuf heures ce matin-là et était encore dans le four de préchauffage, et le planning du four était sur une étiquette en papier attachée au berceau, et l'étiquette n'était dans aucun système, et l'agent ne savait pas que le four existait. Déplacer le changement de série à onze heures et demie aurait mis un jeu de moules froid sur la machine, et un jeu de moules froid produit des verres avec une couture qui échoue au gabarit, et l'usine l'aurait découvert à l'extrémité froide avec 900 verres déjà fabriqués.

Gatti a dit non, en réunion, en une phrase : « Les moules ne sont pas chauds. »

La clause qui en est sortie est la meilleure phrase de l'enveloppe : aucun changement de série ne peut être programmé avant l'heure de l'étiquette de préchauffage plus vingt minutes, et l'étiquette est scannée. La clause a coûté une imprimante à codes-barres et deux jours de temps d'un technicien, et elle a fermé un trou qui était ouvert depuis 2011, et personne n'y était jamais tombé parce que les hommes qui font le changement de série avaient le four dans la tête.

C'est à quoi sert le mode ombre. Ce n'est pas un test de l'agent. C'est un test du propre registre de l'usine, mené par un système qui n'a aucune honte à poser la question que les gens sont trop polis pour poser, qui est : où est-ce écrit ?

## Les deux opérateurs

La sixième semaine est le pilote, et à la douzième l'agent a autorité sur les trois décisions de la page, et l'usine a deux opinions à ce sujet, et toutes deux sont justes.

Samuele Rota, qui a vingt-trois ans et est à l'usine depuis quatre mois, lui fait entièrement confiance, et sa confiance est du genre qui devrait inquiéter un directeur d'usine. Il fait ce que les verres lui disent et il ne vérifie pas, parce que les verres n'ont jamais eu tort dans son expérience, et son expérience dure quatre mois. C'est l'opérateur que le fournisseur mettra dans l'étude de cas.

Elia Gatti, qui est à l'usine depuis vingt-deux ans et qui a l'autorité d'arrêter la ligne, ne lui fait pas confiance, et sa méfiance est du genre qu'un directeur d'usine devrait chérir. Il lit le journal chaque matin. Il vérifie le taux de tirage par rapport à la température de la zone à la main, deux fois par semaine, pour aucune raison qu'il puisse articuler. Il a outrepassé l'agent onze fois en trois mois, et neuf des onze surclassements étaient inutiles, et il le sait, et il continue de surclasser, et les deux qui étaient nécessaires sont la raison pour laquelle il est autorisé à continuer de le faire.

L'usine a besoin des deux et elle a besoin d'eux dans cette proportion : une personne qui utilisera l'outil à sa vitesse, et une personne qui n'y croira pas, et un journal qui enregistre les deux. Une usine avec seulement la première est une usine qui sera surprise. Une usine avec seulement la seconde est une usine qui a acheté un tableau de bord coûteux.

La gestion du changement est la partie difficile des quatre-vingt-dix jours, et elle est difficile pour une raison qu'aucun plan de projet ne contient. L'agent ne menace pas le travail de l'opérateur. Il menace l'autorité informelle du chef d'équipe, et l'autorité informelle est là où réside la véritable connaissance de l'usine.

Un chef d'équipe est la personne qui sait que les moules ont besoin de vingt minutes, que le ratio de cullet devrait être de 39 en février humide, que le technicien viendra à six heures et demie si vous lui dites que la ligne tourne. Cette connaissance est sa position, et elle n'est écrite nulle part, et un système qui l'écrit et agit en conséquence a, d'une manière petite et réelle, pris quelque chose de lui. Il ne le dira pas, parce que cela semble petit, et ce n'est pas petit.

La réponse n'est pas de le rassurer. La réponse est de lui donner l'enveloppe. Le chef d'équipe est la personne qui écrit la page, et la personne qui peut la changer, et la personne qui est appelée quand l'agent veut une seconde clé. Il ne perd pas d'autorité face à l'agent ; il monte d'un niveau, de prendre la décision à définir les termes selon lesquels elle est prise. C'est une promotion, et elle doit être décrite comme telle, devant le propriétaire, sinon elle ne sera pas crue.

La même idée a cinquante ans et vient de l'usine que tout le monde cite et que personne ne copie. Chez Toyota, dans les décennies après la guerre, Taiichi Ohno a construit une ligne où n'importe quel ouvrier pouvait tirer une corde et l'arrêter. La corde n'était pas l'innovation ; l'innovation était ce qui se passait ensuite, à savoir que le chef d'équipe venait, et le problème était réglé, et personne n'était blâmé. Une corde qui arrête une ligne et fait gronder celui qui tire est une corde que personne ne tire. L'andon fonctionne parce que l'autorité d'arrêter est distribuée à la personne la plus proche du problème et que le soutien est garanti.

L'agent est un andon qui se tire lui-même. Il remarque, il arrête ce qui doit être arrêté, et il appelle la personne dont le travail est de venir. Ce qu'il ne doit jamais devenir, c'est une corde qui arrête la ligne et laisse le chef d'équipe l'expliquer le matin.

W. Edwards Deming, qui a enseigné aux Japonais le contrôle statistique des processus en 1950 et a passé le reste de sa vie à dire aux gestionnaires américains qu'ils l'avaient mal compris, a mis l'argument dans une phrase que tout directeur d'usine devrait avoir au mur : l'écrasante majorité des problèmes appartient au système, pas à la personne. Un ouvrier ne peut pas réparer un processus qui a été conçu pour produire le défaut. Si cela est vrai, alors la décision systémique appartient au système, et la personne est libérée pour la décision qui est véritablement la sienne, qui est celle que le système n'a jamais vue auparavant.

## Trois phrases

La transition a un vocabulaire, et elle fait trois phrases de long, et l'usine les traverse dans l'ordre.

La première est : *qu'est-ce qui est en retard, et pourquoi*. C'est une question, et elle ne porte aucune autorité. N'importe qui peut la poser, et la réponse ne coûte rien, et la réponse est la première chose qu'une usine découvre sur elle-même : non pas que les choses sont en retard, ce que tout le monde savait, mais la raison, qui est généralement pas la raison de la réunion. À Vetreria Bosco, la première réponse a été que 61 pour cent des retards venaient de quatre décisions, toutes dans la maison de lots, aucune sur le chemin critique dont l'usine discutait depuis deux ans.

La deuxième est : *que feriez-vous*. C'est une proposition, et elle porte l'autorité d'une opinion. L'agent répond avec une action, une raison, une confiance et un coût, et l'humain décide. C'est la phrase du pilote, et c'est la phrase dans laquelle la plupart des usines devraient rester plus longtemps qu'elles ne le veulent, parce que c'est là que l'usine apprend ce que l'agent sait et que l'agent apprend ce que l'usine acceptera.

La troisième est : *fais-le et dis-le-moi*. C'est une instruction, et elle porte l'autorité. L'agent agit, et il rend compte, et le rapport n'est pas une courtoisie ; c'est le prix de l'autorité. Une usine qui dit *fais-le* sans exiger le *dis-le-moi* n'a pas transféré l'autorité, elle l'a abandonnée.

Les trois phrases sont aussi l'échelle du sixième chapitre, sous la seule forme qu'un directeur d'usine utilisera jamais. L0 est un système qui exécute. L1 est *que feriez-vous*. L2 est *fais-le et dis-le-moi*. L3 est *fais-le à l'intérieur de l'enveloppe et dis-le-moi quand tu en es dehors*. L4 est une usine qui possède le résultat, et presque personne n'y est, et ceux qui disent l'être ont généralement confondu un bon trimestre avec un système.

L'objection à tout cela est que quatre-vingt-dix jours est une fiction, et qu'une vraie usine prend deux ans, et que le calendrier est le genre de chose qu'un consultant met dans une proposition pour faire passer la première facture pour du progrès.

L'objection a raison sur les deux ans et tort sur les quatre-vingt-dix jours, parce que ce n'est pas la même chose. Quatre-vingt-dix jours n'est pas le temps de changer une usine. C'est le temps de faire le premier transfert d'autorité, et de le rendre assez petit pour pouvoir être inversé. Un programme qui prend deux ans pour atteindre son premier transfert a passé deux ans sans preuve, et un programme sans preuve est un programme qui survit sur la croyance du sponsor, et les sponsors changent d'emploi.

Il y a une honnête réserve. Les quatre-vingt-dix jours supposent que l'usine a des données : un historien, un MES, un système de maintenance, un ERP qui peut être lu. Une usine sans eux a besoin d'une phase zéro, et la phase zéro prend le temps qu'elle prend, et aucun calendrier ne devrait prétendre le contraire. Les usines de ce livre avaient toutes les données. C'est pourquoi elles étaient dans ce livre.

## Quatre-vingt-dixième jour

La revue a lieu le huit avril, dans la salle de réunion à côté du bureau des ventes, et elle dure deux heures, et elle produit une page.

La latence médiane des décisions est de quatre minutes, contre trois heures et quarante. Le taux de rebut sur l'article à paroi mince est de 1,9 pour cent, contre 3,4. Le rendement global des équipements est de 74,5 pour cent, contre 71,4, et le gain est presque entièrement dans la qualité et la performance, et aucun n'est dans la disponibilité, qui est le nombre que l'usine poursuivait depuis deux ans. Deux changements de série par semaine sont déplacés par l'agent, et l'usine a cessé de perdre les jeudis après-midi à cause d'eux. Le ratio de cullet a une règle écrite pour la première fois depuis la construction de l'usine, et la règle est de 39 dans un mois humide et de 41 dans un mois sec, et le contremaître de la maison de lots l'a écrite, et elle est sienne.

La page a aussi une colonne que l'usine n'attendait pas, qui est la liste des choses qui n'ont pas bougé. Le four est toujours le goulot d'étranglement et le sera jusqu'à la reconstruction. Le palettiseur s'arrête toujours deux fois par semaine pour un capteur que personne n'a remplacé. Le client de Vérone attend toujours une date que l'usine ne peut pas promettre, parce que la promesse dépend d'une entreprise de transport qui ne partage pas ses données. Et Gatti outrepasse toujours l'agent environ une fois par semaine, et la recommandation de la revue, par écrit, est qu'il devrait continuer de le faire.

La dernière ligne de la page est celle que Ferrero lit deux fois. Elle dit que l'enveloppe est maintenant le document de l'usine et non celui du fournisseur, qu'elle a été modifiée quatre fois en quatre-vingt-dix jours, et que les quatre modifications sont la chose la plus précieuse que le projet a produite, parce que chacune est un endroit où l'usine a découvert quelque chose sur elle-même qu'elle faisait par habitude.

La salle se vide. Ferrero reste un moment avec la page à la main, et je lui pose la question que j'ai posée à chaque usine, qui est ce qu'elle dirait à un directeur d'usine qui commençait lundi.

Elle y réfléchit plus longtemps que je ne m'y attendais.

« Ne commencez pas par la technologie, dit-elle. Commencez par les quatre décisions que vous prenez chaque jour et que vous ne pouvez pas expliquer. Ensuite, découvrez qui les prend quand vous n'êtes pas là. »

Les quatre-vingt-dix premiers jours s'achèvent là, avec une page, quatre amendements, et un chef d'équipe qui outrepasse encore le système une fois par semaine et a raison deux fois par saison.

Un an plus tard, à 6 h 38 du matin, le téléphone mural sera silencieux, car l'appel qui arrivait autrefois à 6 h 40 a déjà reçu une réponse.
