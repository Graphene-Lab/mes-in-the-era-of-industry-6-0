# Chapitre 13 --- La poignée de main avec l'ERP

Paolo Valli se tient devant l'écran dans le bureau au-dessus de la boutique chez Officine Valli, à Brescia, avec une tasse de café dans une main et un tirage papier dans l'autre. Il est 7 h 10 un lundi de novembre, et il fait ce que font les propriétaires d'ateliers de sous-traitance le lundi matin : réconcilier des histoires qui ne concordent pas.

La première histoire est dans Odoo. Il y a neuf ordres de fabrication ouverts, dont trois pour le même client, un constructeur de fours industriels à Parme. La deuxième histoire est sur le tirage papier, qui est une liste de prélèvement du vendredi après-midi, et elle indique que le palier de roulement pour le job 4471 a été reçu et rangé. La troisième histoire est sur l'étagère, où il y a douze paliers de roulement et où la liste de prélèvement en dit quarante, et l'écart n'est pas un mystère : la réception a été comptabilisée vendredi à 16 h 40, à l'arrivée du camion, et le matériau était encore sur la palette près de la porte parce que le cariste était rentré chez lui.

Dans tout cela, une quatrième histoire arrive par e-mail à 7 h 12. Le client de Parme a avancé une date de livraison d'une semaine, parce qu'une ligne dans sa propre usine a été retardée et qu'il a besoin du skid plus tôt que prévu. L'e-mail est poli et ce n'est pas une demande.

Et une cinquième histoire est déjà dans Odoo, saisie vendredi par le technicien de maintenance : le centre d'usinage cinq axes est réservé pour un service de broche jeudi de huit heures à quatorze heures.

Cinq histoires, aucune fausse, et un homme avec une tasse de café. C'est la condition ordinaire de la frontière entre l'ERP et l'usine, et cela a été la condition ordinaire depuis que le premier système MRP a imprimé son premier rapport d'exception dans les années 1970.

L'agent lit les cinq en environ quatre secondes, parce que quatre d'entre elles sont dans la même base de données et que la cinquième est un e-mail qui a été analysé en une demande de modification. Puis il fait ce que fait une personne avec un tableau blanc et un téléphone, et il le fait sous une forme que Paolo peut vérifier.

Il propose une nouvelle séquence. Le job 4471 passe à mercredi, ce qui est possible parce que les paliers de roulement peuvent être rangés à neuf heures et que le cinq axes est libre jusqu'à jeudi. Le job 4468, qui devait tourner sur le cinq axes jeudi matin, passe sur le trois axes, parce que sa tolérance le permet et que le réglage est déjà chargé. Le job 4473, qui est celui dont le client de Parme n'a pas parlé, glisse de deux jours, et l'agent le dit explicitement, avec le nom du client et la clause de pénalité, parce qu'une proposition qui cache son coût n'est pas une proposition.

Puis il fait quelque chose que j'en suis venu à considérer comme la marque d'un système correctement construit. Il dit ce qu'il ne peut pas décider. Le glissement sur le 4473 touche une promesse dans la fenêtre de quatorze jours, et l'enveloppe chez Officine Valli dit qu'une promesse dans les quatorze jours appartient à Paolo. Alors l'agent propose, facture le glissement à quatre cents euros de geste commercial et un appel téléphonique, et attend.

Paolo lit la proposition pendant environ quatre-vingt-dix secondes. Il accepte les deux premiers déplacements, rejette le troisième, et tape une raison : le client du 4473 est celui qui paie à trente jours et ne se plaint jamais, et Paolo préfère absorber deux jours d'heures supplémentaires plutôt que de passer cet appel. Le rejet est enregistré avec son nom et sa raison, et la prochaine fois que l'agent verra un conflit similaire, il saura que ce client mérite d'être protégé.

Voilà la poignée de main. Pas un tuyau, pas un traitement nocturne par lots, pas une spécification d'interface dans un classeur. Une proposition, un coût, une décision, et un enregistrement.

## Ce qu'Odoo a réellement

L'ERP dans cette scène est Odoo, fondé en 2005 par Fabien Pinckaers, qui a commencé sous un autre nom, et qui a passé vingt ans à devenir l'ERP que les petites et moyennes manufactures installent réellement. Il est open source dans son édition communautaire et modulaire d'une manière qui importe pour ce chapitre : les fonctions de fabrication ne sont pas un monolithe mais un ensemble d'applications qui peuvent être installées ensemble ou séparément.

Le cœur est l'application Manufacturing, et elle est organisée autour des objets qu'un atelier utilise réellement. Un ordre de fabrication est l'instruction de fabriquer une quantité d'un produit à une date, et c'est l'unité à laquelle tout le reste se rattache. Une nomenclature est la liste des composants et des opérations que l'ordre consomme, et Odoo les prend en charge à plusieurs niveaux, y compris les kits qui sont assemblés à la livraison plutôt qu'à l'atelier. Un centre de travail est une ressource avec une capacité et un coût, et un ordre de travail est une opération d'un ordre de fabrication assignée à un centre de travail, avec une durée et une séquence. L'application Shop Floor est la vue tablette de ces ordres de travail, où un opérateur enregistre un début, une pause, une quantité et un rebut, et où le suivi du temps se fait. Le Master Production Schedule est le plan grossier qui se situe au-dessus des ordres et répond à la question de combien de quoi, dans quelle semaine.

Autour du cœur, quatre autres applications comptent ici. Quality a des points de contrôle, des contrôles qualité et des alertes qualité : un point de contrôle est une étape du processus où un contrôle doit avoir lieu, un contrôle est la mesure, et une alerte est ce que le système fait lorsque la mesure échoue. Maintenance garde le plan préventif et les demandes, c'est d'où vient le service de broche du jeudi. PLM garde le côté ingénierie, avec des ordres de modification d'ingénierie qui connectent une révision d'un dessin au produit et à la nomenclature. Et Barcode est l'application qui transforme un scanner portatif en interface, ce qui dans un atelier de sous-traitance est souvent la différence entre un enregistrement qui existe et un enregistrement qui est écrit sur une carte à la fin du quart.

Deux autres choses appartiennent à cette liste, et l'une d'elles est une petite blague qu'Odoo joue à toute l'industrie. La première est la box IoT, un petit appareil qui connecte des machines et des balances à Odoo, et que la documentation d'Odoo classe sous le titre MES. Ce n'est pas une affirmation qu'Odoo est un système d'exécution de la fabrication au sens de ce livre. C'est un aveu que la frontière est là où se trouve le travail, et qu'une entreprise vendant un ERP sera éventuellement priée d'atteindre la machine, et l'atteindra avec une box.

La seconde est que tout cela est une seule base de données, et c'est le fait qui rend la poignée de main possible. L'ordre, la nomenclature, le centre de travail, la fenêtre de maintenance, le stock, le coût et le client sont dans les mêmes tables, et les événements de l'usine peuvent être joints à eux sans projet d'intégration. Lorsque l'agent propose de déplacer le job 4471 à mercredi, il ne réconcilie pas deux systèmes. Il lit un système et une étagère.

## Descendre et monter

L'interface entre l'ERP et l'usine a un vocabulaire, et le vocabulaire est plus vieux que la plupart des logiciels qui l'utilisent.

ISA-95, publié en 2000 et standardisé internationalement sous le nom IEC 62264, définit les objets qui traversent la frontière entre le Niveau 3, où vivent les opérations de fabrication, et le Niveau 4, où vit l'entreprise. Un ordre de fabrication descend. Un planning de production descend. Une performance de production remonte, avec les quantités, les temps, les consommations, les rebuts et les résultats qualité. Un lot de matière descend comme une promesse et remonte comme un fait. La norme est aride et elle vaut la peine d'être lue, parce qu'elle règle des arguments qui autrement reviennent tous les six mois : un ordre n'est pas un planning, une consommation n'est pas un rebut, et un ordre de travail n'est pas un centre de travail.

Il existe une forme XML de ce vocabulaire, appelée B2MML, maintenue par MESA International, qui encode les objets ISA-95 sous forme de schémas afin que deux systèmes puissent échanger un ordre sans réunion. La plupart des intégrations modernes n'utilisent pas B2MML directement ; elles utilisent une API REST et JSON, et le vocabulaire survit dans les noms de champs. Ce qui importe n'est pas l'enveloppe. C'est que les deux côtés s'accordent sur ce qu'est un ordre et sur le moment où il cesse de l'être.

Vers le bas, le trafic est faible et il s'agit principalement d'intention : ordres, quantités, dates, priorités, la nomenclature, le routage, la spécification du client, le coût standard. Vers le haut, le trafic est important et il s'agit principalement de preuves : ce qui a été consommé, ce qui a été produit, ce qui a été rebuté, quand la machine s'est arrêtée, quel opérateur était connecté, quels paramètres ont été enregistrés, quel contrôle a réussi ou échoué, et combien tout cela a coûté.

Le mécanisme qui le transporte est une API, et la façon dont l'agent utilise cette API est la partie de ce chapitre que je présenterais devant un auditeur.

L'agent n'écrit pas dans la base de données. Il n'a pas de connexion SQL, pas d'identifiants pour le serveur de base de données, et pas la capacité d'insérer une ligne. Il s'authentifie en tant qu'utilisateur nommé --- un utilisateur créé pour lui, avec un nom qui dit ce qu'il est, et un ensemble de droits d'accès qu'une personne a accordés délibérément --- et il présente un jeton à chaque appel. Dans un déploiement où Odoo est précédé d'une passerelle API, ce jeton est un JWT, un JSON Web Token, signé par la passerelle et de courte durée, de sorte qu'un jeton volé expire en quelques minutes. Dans un déploiement où l'agent parle directement à Odoo, le jeton est la clé API qu'Odoo émet pour cet utilisateur dans ses versions récentes, présentée comme un jeton porteur à chaque requête. Dans les deux cas, l'effet est le même : chaque appel arrive à Odoo comme une requête d'un utilisateur, et Odoo applique les règles que l'entreprise a écrites pour cet utilisateur.

Cette dernière phrase est tout l'argument, et elle mérite d'être déballée. Lorsque l'agent enregistre une consommation de quarante paliers de roulement contre le job 4471, Odoo fait ce qu'il fait pour un être humain qui enregistre la même consommation. Il vérifie que l'utilisateur peut écrire sur cet ordre. Il vérifie que l'emplacement a le stock. Il crée le mouvement de stock, met à jour l'évaluation, et écrit l'écriture comptable si l'entreprise est configurée pour le faire. Il applique les règles multi-sociétés si le groupe a plus d'une entité juridique. Et il écrit une ligne dans la piste d'audit avec le nom de l'utilisateur et l'heure.

Une écriture directe en base de données ne fait rien de cela. Elle met un nombre dans une colonne, et le nombre est maintenant vrai dans la base de données et faux partout ailleurs : le stock est faux, l'évaluation est fausse, l'écriture comptable n'existe pas, et la piste d'audit dit que quelque chose a changé, si elle dit quoi que ce soit. J'ai vu une usine où une intégration écrivait des consommations directement pendant deux ans, et l'inventaire de fin d'année était faux d'un montant qui a pris trois personnes six semaines à trouver, et la cause était une règle d'arrondi qu'Odoo applique et que l'intégration n'appliquait pas.

![Diagram](../../assets/diagrams/d13-erp-boundary.FR.svg)

## Les parties qui peuvent être remplacées

La poignée de main n'est pas un seul programme. C'est un ensemble de services avec un contrat chacun : la passerelle API qui authentifie l'agent, l'historien qui répond ce que l'usine a mesuré, le moteur de documents qui transforme un ordre en PDF, le pont vocal qui transforme un appel en transcription, l'instance Odoo qui possède la transaction. Chacun d'eux peut être remplacé sans réécrire les autres, et c'est ce que signifie la composabilité en pratique. C'est aussi pourquoi le mot microservice n'est pas une mode dans ce chapitre : un service est assez petit pour être compris, remplacé et testé par une seule personne, et le contrat entre deux services est la seule chose qui doit rester stable.

L'interopérabilité est la même idée vue de l'extérieur. L'usine n'achète pas un monolithe et ne s'y adapte pas ; elle garde Odoo pour l'argent, l'historien pour le processus, le moteur de documents pour la loi, et elle demande à l'agent de les composer. La composition est le produit. Les services sont les parties.

## Les trois propriétaires

Les litiges de frontière sont toujours les mêmes trois, et le tableau est le moyen le plus court de les régler.

| Objet | L'ERP possède | Le MES possède | L'agent possède |
|---|---|---|---|
| Ordre | La promesse commerciale : quantité, prix, date, client, conditions | Le routage et les opérations qui la satisferont | Le choix de quel ordre tourne ensuite quand deux ne peuvent pas tourner tous les deux |
| Consommation | Le mouvement de stock, l'évaluation, le coût | Le matériau effectivement pris, par lot, à la machine | La substitution quand le lot spécifié n'est pas là |
| Rebut | La conséquence financière et l'avoir | L'événement, le code raison, la quantité, la preuve | La décision d'arrêter, de retravailler ou d'accepter, dans l'enveloppe |
| Planning | La date promise au client | La séquence qui peut être exécutée cette semaine | Le redessin quand la réalité est en désaccord |
| Qualité | La spécification et la libération | La mesure et l'enregistrement de déviation | Le blocage, quand un paramètre quitte la bande |
| Coût | Le standard, le réel, l'écart | Les heures, les consommations, l'arrêt | Le compromis entre deux coûts, tarifé |
| Enregistrement | La conservation et l'entité juridique | La généalogie as-built | L'assemblage du document et la demande de signature |

Lisez les trois colonnes de gauche à droite et la règle apparaît sans être énoncée. L'ERP possède la transaction. Le MES possède l'événement. L'agent possède la décision entre eux.

Une transaction est une chose qui a une conséquence financière et une identité juridique : un ordre, une facture, un mouvement de stock, un paiement. Elle appartient à l'ERP parce que l'ERP est là où l'argent est compté et où l'auditeur regarde, et parce qu'une transaction qui existe dans deux systèmes est une transaction qui sera éventuellement comptée deux fois.

Un événement est une chose qui s'est produite à un endroit et à un moment : une machine a démarré, un lot a été chargé, un contrôle a échoué, une palette a été filmée. Il appartient au MES parce que le MES est là où se trouve l'horloge de l'usine, et parce que la résolution de l'événement est plus fine que la résolution de la transaction. L'ERP n'a pas besoin de savoir que le four a dérivé pendant neuf minutes. Il a besoin de savoir que l'ordre a été terminé vendredi et a coûté ce qu'il a coûté.

Une décision est une chose qui a une raison : exécuter ceci avant cela, bloquer ce lot, appeler ce client, substituer ce lot. Elle appartient à l'agent, parce que l'agent est le seul des trois qui peut voir la transaction, l'événement et la raison en même temps, et parce qu'une décision qui n'est enregistrée nulle part est une décision qui sera prise à nouveau, moins bien, par quelqu'un qui ne sait pas qu'elle a déjà été prise.

Les litiges se dissolvent quand vous demandez lequel des trois un objet donné est. Le planning est le cas classique. L'ERP possède la date, parce que la date est une promesse avec un prix attaché. Le MES possède la séquence, parce que la séquence dépend d'un réglage, d'un outil et d'une machine que l'ERP n'a jamais vus. L'agent possède le redessin, parce que le redessin est une décision qui échange l'un contre l'autre, et l'échange doit être fait par quelque chose qui peut voir les deux côtés et s'expliquer par la suite. Une usine qui laisse l'ERP posséder la séquence obtient un plan qui est commercialement correct et physiquement impossible. Une usine qui laisse le MES posséder la date obtient une promesse que l'atelier s'est faite à lui-même.

## L'objection du commis

L'objection est celle que je reçois de chaque architecte d'intégration, et elle est délivrée avec la lassitude particulière d'une personne à qui on a demandé de faire parler deux systèmes pendant vingt ans.

*Si l'agent agit comme un utilisateur via une API, vous avez construit le commis de saisie de données le plus cher de l'histoire. Il tape à la vitesse d'un point de terminaison REST. Il ne peut rien faire qu'une personne avec un identifiant ne pourrait pas faire. Et quand l'API n'a pas le point de terminaison dont vous avez besoin --- et elle ne l'a jamais --- vous passerez trois mois à écrire un module pour en ajouter un. Pourquoi ne pas écrire directement dans la base de données et en finir ?*

La première moitié est vraie et ce n'est pas une insulte. Un commis est exactement ce que l'agent est à la frontière, et un bon commis vaut beaucoup. La valeur n'est pas dans la frappe. Elle est dans le fait que la frappe se produit au moment de l'événement, avec la preuve attachée, dans le bon ordre, sans être oubliée un vendredi après-midi.

La seconde moitié est là où l'objection devient utile. L'API est plus lente qu'une écriture en base de données, et elle est plus étroite, et parfois elle manque l'appel dont vous avez besoin. C'est un coût réel, et la réponse n'est pas de la contourner. La réponse est que le point de terminaison manquant est une décision que le vendeur n'a pas encore prise, et le moyen de l'obtenir est un module, un contrôleur, ou une conversation avec le vendeur, tout cela laissant les règles intactes. Un contournement laisse les règles derrière lui, et les règles sont l'entreprise.

Il y a une troisième chose à dire, et elle concerne la responsabilité. Lorsque l'agent écrit via l'API, la piste d'audit dit qu'un utilisateur nommé a fait une chose nommée à un moment nommé. Lorsqu'une intégration écrit dans la base de données, la piste d'audit dit qu'un processus s'est exécuté, et le processus n'a pas de nom qu'un tribunal acceptera. Une usine qui ne peut pas dire qui a changé le chiffre du stock n'a rien automatisé. Elle a retiré une personne d'un enregistrement.

La limite honnête est celle-ci : un agent avec un compte utilisateur est un utilisateur, et un utilisateur peut recevoir trop de droits. La discipline est de créer le compte avec les droits minimaux dont les outils ont besoin, de réviser ces droits lorsque les outils changent, et de traiter le mot de passe du compte comme un secret avec une date de rotation, ce qui est la même discipline qu'une entreprise applique à un administrateur humain et applique moins fiablement à un robot. L'enveloppe d'un chapitre précédent a une ligne pour cela : ce que l'agent peut faire sans demander. Les droits d'accès sont la forme technique de cette ligne, et ils devraient être écrits par la même personne qui a écrit l'enveloppe.

## La frontière comme un contrat

Une intégration, en fin de compte, est un contrat, et un contrat a trois parties.

Il a un vocabulaire : les mots que les deux côtés utilisent pour les objets qui traversent, définis une fois, avec une unité et une direction. Ordre, opération, consommation, rebut, coût, lot, libération. Un contrat dont le vocabulaire est ambigu est un contrat qui sera plaidé, et le plaidoyer est appelé une réunion de réconciliation.

Il a une horloge : le moment auquel chaque côté fait autorité. L'ERP fait autorité pour la date jusqu'à ce que le MES signale un achèvement ; après cela, le MES fait autorité pour ce qui a été fabriqué, et l'ERP fait autorité pour ce que cela a coûté. Un contrat sans horloge produit deux systèmes qui ont chacun raison et sont en désaccord.

Et il a une piste d'audit : un enregistrement de ce qui a traversé, quand, dans quelle direction, et sous l'autorité de qui. Pas un fichier journal qui tourne tous les sept jours. Un enregistrement avec la conservation que la réglementation exige, joint à l'ordre auquel il appartient, de sorte que la question *pourquoi cette facture dit 23 760* puisse être répondue en suivant la piste jusqu'au bon de livraison et au dossier de lot et aux neuf minutes pendant lesquelles la ligne a été ralentie.

Paolo accepte le plan à 7 h 31. Les paliers de roulement sont rangés à 8 h 05, ce qui est quand le cariste arrive, et l'agent remarque le mouvement de stock et confirme que le job 4471 peut commencer mercredi. Le client de Parme reçoit une confirmation à 8 h 12, par e-mail, avec la nouvelle date. Le service de broche du jeudi reste où il était, et la machine trois axes reçoit un travail auquel elle ne s'attendait pas, et le réglage est chargé mardi après-midi parce que l'agent l'a déplacé là.

Rien de tout cela n'est dramatique. C'est un lundi matin dans un atelier de sous-traitance avec neuf ordres et cinq machines, et la différence entre ce lundi et les lundis précédents est que les cinq histoires ont été réconciliées en vingt et une minutes par une personne avec une tasse de café, au lieu de deux heures par une personne avec un tableau blanc, et que la raison du rejet sur le 4473 est écrite et sera là la prochaine fois.

L'anatomie est complète. Le cloud détient les données, l'outil donne des mains à l'agent, les données ont une forme, la boucle tourne à la vitesse de l'usine, la voix atteint les gens, le papier se fait lui-même, et l'ERP et l'usine se serrent la main sur une frontière que tous deux peuvent défendre.

Ce qui reste est de voir le corps entier en mouvement, dans dix usines, sous dix formes de production, lors de dix matins où l'inattendu est arrivé. Le premier d'entre eux est une verrerie dans la province de Bergame, à 03 h 12, avec un four qui a commencé à dériver.
