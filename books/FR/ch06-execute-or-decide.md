# Chapitre 6 --- Exécuter ou décider

Une usine qui fabrique des bouchons en plastique pour bouteilles est un endroit chaud et bruyant à 2 h 40 du matin, les lumières tamisées. Les presses fonctionnent en rangée, chacune se refermant sur son moule avec un bruit sourd que l'on ressent dans le sol avant de l'entendre, et l'air sent le polypropylène chaud et la légère douceur du granulat dans les trémies. Un bouchon met environ quatre secondes à naître. Quarante-huit d'entre eux naissent à la fois, dans un moule de la taille d'une valise, et tombent dans une caisse avec un bruit de grêle.

À 2 h 40, l'écran de la presse douze affiche une cellule rouge. La cellule est étiquetée *cycle drift*, et cela signifie que le temps entre la fermeture du moule et son ouverture augmente depuis environ vingt minutes, ce qui signifie que la matière fondue s'épaissit, ce qui signifie que le filetage du bouchon est formé à une pression que le processus n'aime pas. L'opérateur sur le sol s'appelle Gabriele, il a vingt-neuf ans, il a trois presses à surveiller, et il a déjà vu cette cellule. Il la regarde, regarde la caisse se remplir de bouchons, et fait ce que l'usine lui a appris à faire : il se rend au bout de la rangée pour trouver le chef d'équipe.

Le chef d'équipe s'appelle Elisa. Elle est au téléphone avec l'entrepôt, car un camion est arrivé à la mauvaise porte, et au moment où Gabriele la trouve et lui explique, et qu'elle redescend la rangée pour regarder la tendance, onze minutes se sont écoulées. Ils regardent l'écran ensemble. La tendance monte toujours. Elisa fait le calcul que l'écran ne peut pas faire : le changement de moule est à cinq heures, la commande est due jeudi, arrêter la presse pour un contrôle coûte environ quarante minutes, et la dérive pourrait se résorber d'elle-même, comme en septembre. Ils décident de continuer à faire tourner et de vérifier les bouchons à la fin du poste.

À sept heures, le contrôle qualité découvre que neuf cents bouchons ont un diamètre de filetage au bas de la bande de tolérance. Ce ne sont pas exactement des rebuts. Ce sont un lot qu'un client pourrait rejeter, et l'usine passera la matinée à décider si elle les expédie avec une note de concession. Elisa écrit l'épisode dans le livre de poste, en trois lignes, et ces trois lignes sont la seule trace qu'il laissera.

À deux cents kilomètres de là, dans le même groupe, une usine avec les mêmes presses, les mêmes moules et le même MES fabrique le même produit la même nuit. À 2 h 41, sa presse douze affiche la même cellule rouge, car le modèle de données est le même et la tendance est la même. Et à 2 h 41, l'agent réduit le cycle de trois pour cent, ce qui abaisse la pression de la matière fondue à la porte, et maintient ce réglage pendant onze minutes, et regarde la tendance s'aplatir, et à 2 h 58, il écrit une note pour le chef d'équipe qui arrive à six heures : presse douze, dérive de cycle, corrigée en ralentissant de trois pour cent, quarante bouchons dans la caisse de concession, commande 4471 toujours pour jeudi.

Personne n'est réveillé. Rien de dramatique ne se produit. La différence entre les deux usines est de neuf cents bouchons et une matinée de discussions, et ce n'est pas une différence d'intelligence, car les deux systèmes ont vu la même chose au même moment. C'est une différence dans l'endroit où la vision et l'action étaient situées.

## Cinq échelons

Le vocabulaire de cette différence vient de l'automobile, et il vaut la peine de l'emprunter avec précaution car c'est la taxonomie la plus claire que quiconque ait construite pour ce problème.

En 2014, une société d'ingénierie, SAE International, a publié une norme classifiant l'automatisation de la conduite en six niveaux, du zéro, où l'humain fait tout, au cinq, où le véhicule fait tout partout. Les niveaux ont été révisés en 2021 et les détails sont débattus depuis, mais la forme de l'échelle est désormais un bien commun. Ce qui compte à son sujet, ce ne sont pas les voitures. C'est que l'industrie a accepté une définition de l'autonomie dans laquelle la question n'est pas *combien la machine peut faire* mais *qui est responsable quand elle le fait*.

La même échelle, avec les pédales en moins, décrit une usine.

Au niveau zéro, le système exécute. Il reçoit un itinéraire et le suit : cette commande, cette machine, cette séquence, ce temps standard. C'est le MES traditionnel, et ce n'est pas une critique. Exécuter un itinéraire correctement, à l'échelle d'une usine, est une véritable réussite, et les systèmes qui le font sont la raison pour laquelle une usine moderne peut promettre une date de livraison.

Au niveau un, le système recommande. Il observe l'usine et propose : exécutez 8120 avant 8121, car le moule est en retard. Une personne accepte ou refuse. La plupart des analyses vendues à l'industrie au cours de la dernière décennie vivent ici, et c'est un endroit frustrant où vivre, car une recommandation qui arrive au mauvais moment est pire qu'aucune recommandation.

Au niveau deux, le système décide et rend compte. Il agit dans un domaine étroit et bien compris, et il dit à une personne ce qu'il a fait par la suite. La correction à 2 h 41 dans la deuxième usine est de niveau deux : une petite action, prise sans demander, rapportée avant que le chef d'équipe ait enlevé son manteau.

Au niveau trois, le système décide à l'intérieur d'une enveloppe, et l'enveloppe est négociée à l'avance. Il peut agir dans un éventail plus large de situations, y compris celles que personne n'a anticipées, tant que l'action reste dans les limites : autant d'argent, autant de temps, autant de risque pour une promesse client, rien qui touche à la sécurité. En dehors des limites, il s'arrête et demande. La personne n'est pas dans la boucle ; la personne est sur la boucle, regardant la boucle plutôt que de la tourner.

Au niveau quatre, le système possède le résultat. Il fait fonctionner un processus de bout en bout, y compris les exceptions, et il est mesuré sur le résultat plutôt que sur la conformité. Une personne peut encore le révoquer, et la révocation est le point : une autorité qui peut être retirée est différente d'une autorité qui ne peut pas l'être.

![Diagramme](../../assets/diagrams/d06-autonomy-ladder.FR.svg)

J'ai mis l'échelle dans le livre parce qu'elle rend visible un fait inconfortable. La plupart des usines qui se décrivent comme automatisées sont au niveau zéro ou au niveau un, et celles qui sont au niveau deux sont généralement au niveau deux pour une seule fonction, comme une alarme, tandis que le reste de l'usine tourne à zéro. Les échelons ne sont pas un modèle de maturité, dans lequel tout le monde est censé grimper jusqu'en haut. Ils sont une description de l'endroit où se situe l'autorité, et différents processus méritent des réponses différentes. Un fourneau ne devrait probablement jamais être au niveau quatre. Un générateur de rapports n'a aucune raison d'être au niveau un.

## L'enveloppe

L'enveloppe est le document le plus important dans une usine dirigée par des agents, et ce n'est pas un paramètre logiciel. C'est une page, ou un ensemble de pages, qu'un directeur d'usine signe, et elle dit quatre choses.

Elle dit ce que l'agent peut faire sans demander. À l'usine de bouchons, c'est : ajuster un temps de cycle de cinq pour cent maximum, ajuster un temps de maintien de dix pour cent maximum, mettre au rebut jusqu'à deux cents pièces sans une deuxième signature, réorganiser les ordres de fabrication au cours de la même semaine si aucune promesse client n'est affectée, et envoyer un document standard à un client.

Elle dit ce que l'agent peut faire et doit rapporter. C'est : tout ajustement entre cinq et huit pour cent, tout rebut entre deux cents et mille pièces, toute réorganisation qui touche une promesse dans une fenêtre de quatorze jours. Ces actions se produisent, puis une personne les lit, et la lecture n'est pas optionnelle.

Elle dit ce qui nécessite une deuxième clé. C'est : tout changement à la date de livraison d'un client, tout achat supérieur à deux mille euros, toute déviation d'un processus validé dans un produit réglementé, toute action qui affecte un lot déjà libéré vers l'entrepôt. Une deuxième clé signifie une personne, nommée, avec l'autorité de dire oui, et le registre montre les deux noms.

Et elle dit ce qui est interdit, absolument, en toute circonstance. C'est : outrepasser un verrou de sécurité, désactiver un garde, faire fonctionner une machine en dehors de ses limites de fonctionnement validées, libérer un lot qui a échoué à une spécification, et agir sur les données médicales ou personnelles d'une personne. La liste des interdictions est courte, et elle est courte exprès. Une longue liste d'interdictions est le signe que personne n'a réfléchi à l'enveloppe ; c'est une façon d'éviter la décision en interdisant tout.

Les quatre dimensions de l'enveloppe sont l'argent, le temps, la sécurité et la promesse client, et chaque clause est une réponse à l'une d'elles. Combien peut-il dépenser ? Combien de temps peut-il prendre, ou donner ? Que peut-il faire près d'une personne ? Que peut-il faire à une promesse que l'entreprise a faite à quelqu'un à l'extérieur ?

Rédiger l'enveloppe est difficile, et c'est difficile d'une manière qui est bonne pour l'entreprise. Cela force une équipe de direction à dire, à haute voix, ce qu'elle fait réellement confiance à ses propres chefs d'équipe de faire, ce qui est une question que la plupart des usines n'ont jamais répondu explicitement.

J'ai assisté à l'une de ces réunions à l'usine de bouchons, dans une pièce avec un tableau blanc et une machine à café à laquelle on en avait demandé trop. Il y avait cinq personnes : le responsable des opérations, le responsable qualité, et les trois chefs d'équipe, qui avaient été retirés des nuits pour l'après-midi et n'étaient pas ravis. La question au tableau était de savoir combien de rebuts l'agent pouvait accepter sans demander. Le responsable des opérations a dit deux cents pièces, parce que c'était le nombre dans la procédure. Le premier chef d'équipe a dit cinquante, parce que sur son poste, un mauvais moule était généralement un mauvais moule et deux cents, c'était beaucoup de bouchons. Le second a dit cinq cents, parce qu'arrêter une presse pour un contrôle coûtait quarante minutes et qu'il préférait perdre cinq cents bouchons plutôt que quarante minutes d'un jeudi. Le troisième n'a rien dit pendant un moment, puis a dit que cela dépendait du client, et que la procédure n'avait jamais fait cette distinction.

Les quarante minutes qui ont suivi valaient plus que le logiciel. À la fin, le responsable des opérations a découvert que ses trois chefs d'équipe opéraient avec trois seuils différents depuis des années, qu'aucun d'eux ne correspondait à la procédure, et que la différence n'était jamais apparue dans aucun rapport parce que les rapports comptaient les rebuts, pas les décisions. L'enveloppe qu'ils ont signée cet après-midi-là contenait un tableau avec une colonne client, et ce tableau venait des chefs d'équipe, pas du fournisseur.

## Dix fonctions

Le tableau est l'argument de ce chapitre sous forme compressée. Il compare ce qu'un MES traditionnel fait avec ce qu'un MES dirigé par des agents fait, à travers les dix fonctions qui occupent la majeure partie du temps de décision d'une usine. La colonne de droite n'est pas une promesse pour chaque usine. C'est une description de ce qui devient possible lorsque le système qui sait est aussi le système qui agit.

| Fonction | MES traditionnel | MES dirigé par des agents |
|---|---|---|
| Planification | Un plan à capacité finie, généré chaque nuit ou chaque semaine, puis gelé jusqu'à la prochaine exécution | Un plan qui est redessiné lorsque la réalité est en désaccord, avec le coût de chaque changement rendu explicite |
| Dispatch | Ordres de fabrication mis en file d'attente à une station ou imprimés pour un plateau | Une séquence choisie en fonction de l'état en direct de la ligne, avec la raison donnée à l'opérateur |
| Qualité | Cartes SPC, retenues, dossiers d'écart et réunion de disposition | Paramètres corrélés avant que le défaut n'apparaisse, un lot retenu tôt, preuves jointes à la libération |
| Maintenance | Demandes d'intervention, un calendrier préventif et un arriéré | Une intervention prédictive placée dans le plan de production, avec la pièce commandée et la fenêtre réservée |
| Traçabilité | Une généalogie as-built qui répond à une requête avec une liste de lots | Une reconstruction qui répond à une question en langage et propose la portée d'un rappel |
| Documents | Modèles, registres imprimés et signatures collectées a posteriori | Le registre, le certificat et le bon de livraison générés au moment de l'événement, dans le format du client |
| ERP | Un échange nocturne de commandes et de confirmations, réconcilié le lendemain matin | Une boucle fermée par événement, avec les différences réconciliées et les exceptions escaladées avec une recommandation |
| Voix | Rien. Un téléphone sur le bureau, répondu par celui qui est le plus proche | Appels répondés et passés, spécifications lues à haute voix, et la conversation enregistrée comme un événement |
| Analytique | Tableaux de bord et rapports qui décrivent ce qui s'est passé | Questions répondues en langage, avec l'action proposée et son coût attachés |
| Exceptions | Une alarme, une personne, une réunion et une note dans le livre de poste | Géré à l'intérieur de l'enveloppe, ou escaladé à l'extérieur avec une recommandation et une échéance |

Lisez la colonne de droite de haut en bas et remarquez que ce n'est pas une liste de fonctionnalités. C'est une liste de verbes : redessiner, choisir, corrélater, placer, reconstruire, générer, fermer, répondre, proposer, gérer. Chacun d'eux est quelque chose que l'usine fait déjà, chaque jour, à la main, à une vitesse fixée par la rapidité avec laquelle une personne peut marcher.

## L'objection concernant la machine

L'objection est celle que j'entends le plus souvent, et elle est généralement dite à voix basse, par quelqu'un ayant trente ans d'usine, après la fin de la réunion et le retrait des diapositives. *Je ne veux pas qu'une machine décide.*

J'ai appris à ne pas discuter avec elle, car ce n'est pas un argument sur les machines. C'est une déclaration sur la confiance, et la confiance se gagne par des preuves plutôt que par l'architecture. Alors laissez-moi essayer d'y répondre avec des preuves.

Le premier élément de preuve est que l'usine délègue déjà. Elle délègue à un planificateur, qui est une personne suivant une règle écrite il y a des années par quelqu'un qui n'est plus là. Elle délègue à un chef d'équipe, qui décide à 2 h 45 avec des informations incomplètes et un téléphone à la main. Elle délègue à une habitude : la façon dont nous faisons toujours le changement de moule, la séquence que nous utilisons toujours le jeudi, le fournisseur que nous appelons toujours. Aucune de ces délégations n'est écrite, aucune n'est auditable, et toutes sont des décisions que l'usine a déjà remises à quelque chose d'autre que la personne nominalement responsable.

La question n'est donc pas de savoir s'il faut déléguer. C'est de savoir si le délégué peut s'expliquer, être interrompu et être tenu responsable.

Une habitude ne peut pas s'expliquer. Une règle ne peut s'expliquer que dans les termes dans lesquels elle a été écrite, qui sont généralement obsolètes. Un chef d'équipe peut s'expliquer, et c'est précisément sa valeur : elle peut vous dire pourquoi elle l'a fait, elle peut être interrompue au milieu de l'action, et elle peut être tenue responsable par la suite. C'est la norme que l'agent doit atteindre, et c'est une norme plus élevée que celle que nous appliquons au planning.

Le deuxième élément de preuve concerne l'alternative. Lorsque le système ne décide pas, la décision ne disparaît pas. Elle se déplace vers la personne ayant le moins d'informations et le moins de temps, qui est généralement l'opérateur sur le sol à 2 h 40 du matin, qui porte maintenant un jugement sur la pression de la matière fondue avec trois presses à surveiller et aucun enregistrement de ce qui s'est passé la dernière fois. Ce n'est pas un arrangement plus sûr. C'est un arrangement dans lequel le risque est réel et l'enregistrement est manquant.

Et le troisième élément est l'enveloppe elle-même. Une machine qui décide à l'intérieur de limites qu'un directeur d'usine a écrites, avec un journal qu'une personne peut lire, et un interrupteur qu'une personne peut actionner, n'est pas le même type de chose qu'une machine qui décide. Elle est plus proche d'un nouvel employé avec une période d'essai et une description de poste claire. La peur que l'objection exprime est une peur de l'autorité non responsable. La réponse n'est pas de retenir l'autorité. C'est de la rendre responsable, ce qui est une chose que nous savons faire, car nous le faisons avec les gens.

Il y a un vrai risque de l'autre côté, et je veux le nommer parce que c'est celui auquel l'objection pointe réellement. Lisanne Bainbridge l'a décrit en 1983 : plus un système automatise, plus l'être humain est laissé avec le résiduel, le rare, le cas le plus difficile, et moins il a de pratique à ce sujet. Une usine qui place son agent au niveau trois et ses gens au niveau zéro n'a pas résolu le problème. Elle a déplacé la difficulté vers le moment précis où une personne est le plus nécessaire. La réponse, que le chapitre précédent a longuement argumentée, est que l'être humain garde l'enveloppe et l'exception, et qu'on lui donne le répétition et l'explication qui maintiennent la compétence en vie. L'agent prend la boucle. La personne prend la frontière.

## Le témoin et le superviseur

Il y a une phrase que j'ai utilisée dans chaque réunion sur ce sujet pendant trois ans, et je vais la mettre ici parce que c'est la version la plus courte de l'argument.

Le MES traditionnel est un témoin. L'agent est un superviseur.

Un témoin est précieux et sans reproche. Il a vu ce qui s'est passé, il peut être appelé à témoigner, et personne ne s'attend à ce qu'il soit intervenu. Lorsqu'un lot est rappelé, le MES peut vous dire quels lots sont concernés, et c'est un bien véritable, et c'est le bien que les trente dernières années de logiciels de fabrication ont été construites pour délivrer. Mais un témoin ne peut pas être blâmé pour ce qu'il a vu. Si l'usine a exécuté la mauvaise séquence et expédié les mauvais bouchons, le MES produira un enregistrement parfait de l'erreur, et l'enregistrement sera utilisé dans la réunion où quelqu'un d'autre est blâmé.

Un superviseur est un rôle différent. Un superviseur remarque, décide, agit et explique. Un superviseur peut être interrompu, peut être contredit, et peut avoir tort. Lorsque le poste se passe mal, le superviseur est dans la pièce où la question est posée, et la réponse est attendue d'être spécifique : qu'avez-vous vu, qu'avez-vous fait, pourquoi, et que feriez-vous différemment. C'est un rôle inconfortable, et c'est le rôle que l'usine a toujours donné à une personne, et c'est le rôle qu'un système peut maintenant tenir, mal d'abord et puis mieux, à condition que l'enveloppe soit écrite et que le journal soit tenu.

Le passage du témoin au superviseur est la totalité de l'Industrie 6.0, et il est plus petit et plus grand qu'il n'y paraît. Plus petit, parce que rien ne change dans l'usine : les presses, les moules, les bouchons, les clients sont tous les mêmes. Plus grand, parce que la question *qui a décidé ceci* a enfin une réponse qui n'est pas un haussement d'épaules, et la réponse vient avec un temps, une raison et un nom.

À l'usine de Lombardie, la note que l'agent a laissée au chef d'équipe à six heures faisait onze lignes. Elle disait ce qu'il avait vu, ce qu'il avait fait, ce qu'il n'avait pas fait, et ce qu'il voulait qu'elle vérifie. Elle l'a lue en environ une minute, l'a paraphée, et est allée regarder la presse douze. Ce n'est pas une révolution. C'est un mardi, et c'est le premier mardi depuis trente ans où l'usine a su à 2 h 41 et a agi à 2 h 41, et le registre des deux a survécu jusqu'au matin.

Pour juger un superviseur, il faut voir le corps : les mains, la mémoire, la voix, le papier qu'il produit, la façon dont il parle à l'ERP. La Partie II ouvre ce corps, pièce par pièce, en commençant par la pièce où vivent ses données, qui n'est pas une pièce que quelqu'un visite.
