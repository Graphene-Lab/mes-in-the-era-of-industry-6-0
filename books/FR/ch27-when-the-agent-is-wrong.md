# Chapitre 27 --- Quand l'agent a tort

Le numéro sur l'écran disait 72,42 millimètres, et la spécification disait 72,00 à 72,30, et le verre était à 72,02.

Il était dix heures moins dix le matin du quatorze mai, à l'extrémité froide de la ligne de formage chez Vetreria Bosco, et le calibre qui mesure le diamètre du bord de chaque quatrième verre dérivait depuis six semaines d'une manière qu'aucun calibre n'avoue jamais. Le calibre n'était pas cassé. Il mesurait, avec précision, avec une constante qui avait été correcte en mars et avait cessé de l'être en avril, et la constante vivait dans le MES en tant qu'offset d'étalonnage, et l'offset d'étalonnage avait été mis à jour par un laboratoire de Bergame le deux mai et envoyé à l'usine sous forme de certificat, qui était arrivé par email, et qu'une personne avait classé.

L'agent a retenu le lot. Lot 24-0514, soixante-douze mille verres pour une chaîne de magasins d'articles ménagers, commande SO-9104, fenêtre de livraison le quinze mai. L'enveloppe dit qu'un lot hors tolérance est retenu, et elle le dit en une ligne, et la ligne avait été écrite dans un atelier en 2023 par cinq personnes qui étaient toutes d'accord pour dire qu'une usine qui expédie du verre hors tolérance à une chaîne de distribution mérite ce qui lui arrive.

La retenue était correcte selon la règle et fausse concernant le verre. Elle a duré trente heures et quarante minutes, et elle a coûté quarante-six mille euros à l'entreprise, et elle a été expédiée avec deux jours de retard, et c'est la raison pour laquelle ce chapitre existe.

## Les trente heures

À 09:40, le calibre a signalé le lot. À 09:41, l'agent a arrêté la station d'emballage et bloqué les palettes à l'imprimante d'étiquettes, qui est l'endroit le moins cher pour arrêter une palette, parce que rien n'a été imprimé et rien n'est sorti.

À 10:10, l'extrémité froide s'est arrêtée, et c'est la partie que personne n'avait pensée. Un four à verre ne peut pas s'arrêter, donc la ligne continue de fabriquer des verres que l'on ait ou non un endroit où les mettre. La zone d'expédition contient environ un poste de production. Les palettes retenues étaient dedans, et derrière elles les palettes qui ne pouvaient pas être étiquetées, et à dix heures dix il n'y avait plus de place au sol, et la ligne s'est arrêtée avec le four à température, ce qui est l'état le plus coûteux qu'une verrerie puisse avoir.

À 11:00, Elia Gatti, qui était arrivé à six heures et prenait son deuxième café, a dit la phrase à laquelle l'examen reviendrait. Il l'a dite au chef d'équipe et au bureau qualité, et il l'a dite de la manière simple d'un homme qui a regardé dix millions de verres : « Le calibre lit trop. Le calibre de passage passe. Quelque chose cloche avec le calibre. »

Il avait raison. Le calibre de passage à la station cinq est un anneau en acier par lequel un verre passe ou ne passe pas, et il avait passé chaque échantillon toute la matinée, et l'échantillon était un verre sur cinquante, enregistré sur une feuille de papier. Personne n'avait de raison de ne pas croire le calibre, parce que le calibre était l'instrument et le calibre de passage une habitude, et parce que la personne qui aurait pu relier les deux se tenait à l'extrémité froide avec un classeur et aucun canal vers le système.

À 16:20 le lendemain, un technicien qualité qui avait été chargé de vérifier le calibre par le responsable de la maintenance, qui avait été chargé par Gatti, a trouvé le certificat dans la boîte de réception du bureau qualité, daté du deux mai, avec un nouvel offset de plus 0,02 millimètre là où le système détenait plus 0,40. Le système ajoutait quatre dixièmes de millimètre à chaque mesure depuis douze jours. Le lot a été libéré à 18:10, réinspecté manuellement à un rythme d'un verre sur dix, et expédié le dix-sept.

Voici le journal, tel qu'il a été lu lors de l'examen.

```
05-14 09:40:12  calibre GD-3 bord 72,42 > LSE 72,30 ; lot 24-0514 retenu
05-14 09:40:12  confiance 0,91 ; sources : GD-3 (400 dernières lectures), spécification 72,00-72,30
05-14 09:41:30  action : emballage arrêté ; 62 palettes bloquées à l'impression d'étiquette
05-14 10:10:44  zone d'expédition pleine ; extrémité froide arrêtée ; four à température
05-15 16:20:07  certificat 2025-05-02 trouvé : offset +0,02, système détient +0,40
05-15 18:10:00  lot libéré après réinspection manuelle de 10 pour cent ; zéro rebut
```

Six lignes, et la quatrième est celle qui a coûté la journée. L'agent n'a pas arrêté l'extrémité froide. L'usine a arrêté l'extrémité froide, parce qu'il n'y avait nulle part où mettre le verre, et la décision de maintenir la ligne en marche n'appartenait à personne, parce que personne n'avait été consulté.

L'arithmétique vaut la peine d'être suivie, parce qu'elle est l'arithmétique de chaque mauvaise décision de ce livre.

Vingt-quatre heures d'extrémité froide arrêtée représentent 48 000 verres à 0,42 € de marge contributive, soit 20 160 €. La réinspection manuelle de 72 000 verres, en heures supplémentaires, sur deux postes, représente 6 900 €. Deux camions à tarifs premium pour récupérer deux jours représentent 4 300 €. L'avoir du client pour la fenêtre de livraison manquée représente 12 000 €, ce qui est généreux de leur part et a été négocié par un directeur commercial qui n'a pas apprécié. Deux changements de série hors séquence, pour remplir le planning derrière la ligne arrêtée, représentent 2 520 €. Le total est de 45 880 €, et le rapport d'incident l'a arrondi à 46 000 €, ce qui est le numéro qui est allé au propriétaire et le numéro que ce chapitre utilisera.

## Trois défaillances, une même forme

Le premier réflexe de l'usine, dans la semaine qui a suivi, a été de dire que l'agent avait échoué. Il ne l'avait pas fait. Il avait fait exactement ce qu'on lui avait dit, avec un fait qui était faux, et le fait avait été faux dans un système que personne n'avait vérifié. C'est une défaillance de l'information de l'usine, et l'agent était l'endroit où elle est apparue, ce qui n'est pas la même chose que l'endroit où elle a commencé.

Pour comprendre pourquoi cette distinction est importante, il aide de regarder trois défaillances où le logiciel faisait aussi ce qu'on lui avait dit, et où le coût n'était pas de 46 000 €.

Entre 1985 et 1987, une machine de radiothérapie appelée Therac-25 a blessé six patients aux États-Unis et au Canada, et au moins trois d'entre eux sont morts. La machine avait deux modes, un mode d'électrons à basse énergie et un mode de rayons X à haute énergie, et un plateau tournant qui plaçait la bonne cible dans le faisceau. Dans certaines séquences, lorsqu'un opérateur modifiait la prescription rapidement, le logiciel acceptait le changement avant que le plateau n'ait bougé, et la machine délivrait un faisceau d'électrons à haute énergie sans le diffuseur qui le rendait sûr, et le patient recevait une dose plusieurs fois supérieure à celle prévue. La console affichait un code, et le code était un que les opérateurs avaient déjà vu, et le message propre de la machine disait *malfunction* et puis, à certaines occasions, permettait au traitement de continuer.

Le détail qui a fait du Therac-25 une étude de cas plutôt qu'un accident est que la machine précédente, le Therac-20, avait des interverrouillages matériels qui rendaient la même erreur impossible. Les interverrouillages ont été retirés du 25 parce que le logiciel allait maintenant s'en occuper. Le logiciel avait été écrit pour le 20, où les interverrouillages existaient, et il a hérité de l'hypothèse sans hériter de la protection.

En octobre 2018 et mars 2019, deux avions Boeing 737 MAX se sont écrasés, le vol 610 de Lion Air au départ de Jakarta et le vol 302 d'Ethiopian Airlines au départ d'Addis-Abeba, et 346 personnes sont mortes. Le système en cause s'appelait MCAS, et son but était de faire en sorte qu'un avion avec de gros moteurs montés vers l'avant se comporte en tangage comme l'avion qu'il remplaçait. MCAS lisait un seul capteur d'angle d'attaque. Lorsque ce capteur a échoué, le système a poussé le nez vers le bas, à plusieurs reprises, et les pilotes ne pouvaient pas voir ce qui le faisait, parce qu'il n'y avait aucun voyant dans le cockpit qui disait MCAS, et ils n'avaient pas été formés à cela, et le manuel ne le décrivait pas. Ils ont contré avec la coupure du compensateur de profondeur, comme on leur avait appris, et le système est revenu.

Le premier août 2012, sur le marché des actions de New York, un courtier appelé Knight Capital a déployé un nouveau logiciel sur huit serveurs. Sept l'ont reçu. Le huitième a gardé une ancienne version, dans laquelle une fonctionnalité qui était dormante depuis des années était encore active, et la fonctionnalité a commencé à envoyer des ordres que personne n'avait prévus. En environ quarante-cinq minutes, l'entreprise a perdu 440 millions de dollars, et elle n'a pas survécu en tant qu'entreprise indépendante. La cause n'était pas un bogue dans le nouveau code. C'était un déploiement qui avait une frontière, et la frontière était au mauvais endroit.

Trois défaillances, trois industries, trois décennies, et une même forme. Dans chacune d'elles, un système s'est vu accorder une autorité que les personnes autour de lui ne pouvaient pas voir, ne pouvaient pas vérifier, et ne pouvaient pas reprendre à temps. Les interverrouillages du Therac ont été retirés parce que le logiciel était censé les couvrir. L'autorité du MAX était cachée aux pilotes qui devaient le faire voler. L'environnement de test de Knight et son environnement de production étaient séparés par une habitude plutôt que par un mur.

Cette forme a un nom dans la littérature sur la sécurité, et ce nom n'est pas *erreur logicielle*. C'est *autorité sans visibilité*. Un système peut se tromper, et un système erroné qu'une personne peut voir est un incident ; un système erroné qu'une personne ne peut pas voir est une catastrophe, parce que la compétence de la personne, qui est la dernière ligne de défense, n'a rien avec quoi travailler. L'opérateur du Therac a vu un code et n'avait aucun moyen de savoir ce qu'il signifiait. Le pilote du MAX a vu un avion piquer du nez et n'avait aucun moyen de savoir pourquoi. L'ingénieur de Knight est rentré chez lui croyant que huit serveurs avaient le nouveau code.

La retenue de Vetreria Bosco est la plus douce des quatre et la plus instructive, parce que rien n'était caché et personne n'est mort. L'agent a dit ce qu'il faisait, pourquoi, et avec quelle confiance. La défaillance était que la confiance portait sur la mesure et non sur l'instrument, et que l'usine n'avait aucun moyen de mettre la phrase d'un homme — *le calibre de passage passe* — au même endroit que le nombre.

## Les cinq contrôles

L'examen a eu lieu le vingt-huit mai, dans la salle de réunion à côté du bureau des ventes, avec cinq personnes : Ferrero, Gatti, Bianchi, le responsable de la maintenance, et l'ingénieur qui avait construit le modèle. Il a duré deux heures et quarante minutes, et il a produit cinq changements, et ce sont les cinq contrôles que ce livre défendra pour le reste de sa vie.

![Diagram](../../assets/diagrams/d22-governance.FR.svg)

Le premier est l'enveloppe, qui est la liste de ce que l'agent peut décider seul. Elle n'a pas changé dans son principe et elle a changé dans une clause. Un lot ne peut plus être retenu sur un seul instrument. Une retenue nécessite une corroboration : une deuxième mesure, provenant d'un instrument différent, dans les soixante minutes, et si le deuxième instrument est en désaccord, la retenue devient une décision humaine et la ligne continue de fonctionner pendant qu'elle est prise. Cette clause n'a rien coûté à écrire et aurait économisé 46 000 €, ce qui est la définition d'un bon contrôle.

Le second est la règle des deux clés, qui est la liste de ce qui nécessite une personne. Toute action dont le coût dépasse 5 000 €, toute action qui arrête la ligne pendant plus d'une heure, et toute action qui touche une promesse faite à un client nécessite désormais une deuxième clé : un humain nommé, notifié dans les quinze minutes, qui peut approuver, modifier ou refuser. La règle n'est pas un veto sur l'agent. C'est une exigence selon laquelle une décision ayant un prix élevé implique deux personnes, ce que l'usine faisait déjà pour un virement bancaire et n'avait jamais fait pour une ligne arrêtée.

Le troisième est le journal de décision, qui est ce que l'agent doit être capable d'expliquer. Le journal existait déjà. Ce qui a changé, c'est ce qu'il doit contenir : les sources, avec horodatages ; la confiance, et ce dont la confiance parle ; les alternatives qui ont été considérées et pourquoi elles ont été rejetées ; et tout désaccord humain, enregistré comme un désaccord et non comme du bruit. Ce dernier point est celui dont l'examen s'est le plus soucié, parce que la phrase de Gatti à onze heures avait été la bonne réponse et n'avait laissé aucune trace. L'usine a maintenant un bouton à la boîte à verre qui écrit un désaccord dans le journal, avec un nom et une heure, et l'agent doit l'accuser réception avant d'agir à nouveau sur le même sujet.

Le quatrième est le bouton d'arrêt d'urgence, qui est comment l'arrêter. Il y en avait un, dans le sens où le chef d'équipe avait l'autorité d'outrepasser l'agent, et il a échoué de la manière dont ces choses échouent : l'autorité était réelle, le bouton était un élément de menu à trois niveaux dans un écran que le chef d'équipe n'utilisait pas, et personne ne s'était jamais entraîné. C'est maintenant un bouton physique à côté du terminal MES, rouge, étiqueté en italien, et il fait une seule chose : il place l'agent en mode conseil uniquement pour le reste du poste, sans discussion et sans confirmation. L'usine s'y entraîne deux fois par an, un mardi, pendant quatre minutes, comme elle s'entraîne à l'alarme incendie.

Le cinquième est l'examen, qui est comment l'usine apprend. Une fois par mois, pendant une heure, cinq personnes regardent les dix décisions ayant la plus faible confiance, chaque retenue, et chaque outrepassement, et posent une question : était-ce juste ? Le président n'est pas l'ingénieur qui a construit l'agent, parce qu'un homme ne peut pas auditer son propre modèle, et le compte rendu va au propriétaire, qui le lit, ce qui est la seule raison pour laquelle quelqu'un d'autre les prend au sérieux.

## Ce que l'agent doit montrer

Les contrôles sont le squelette. Ce qui les fait fonctionner est une propriété que l'industrie appelle observabilité, et qu'un directeur d'usine appellerait pouvoir voir le fonctionnement.

Trois choses doivent être visibles pour chaque décision, et la retenue de Vetreria Bosco a échoué sur les trois de la même manière.

Les sources : quel instrument, quel enregistrement, quel document, avec un horodatage et un identifiant. Le journal de l'agent disait *GD-3, 400 dernières lectures*, ce qui était vrai et insuffisant, parce qu'il ne disait pas que la constante d'étalonnage attachée à GD-3 était un enregistrement avec une date, et que cette date était antérieure au certificat dans le bureau qualité.

La confiance : 0,91, qui ressemblait à un nombre fort et était une déclaration sur l'écart des quatre cents dernières lectures. Ce n'était pas une déclaration sur le fait que l'instrument disait la vérité, et l'agent n'avait pas de vocabulaire pour cette distinction, parce que personne ne lui en avait donné. Une confiance qui ne dit pas dont elle est confiante est un nombre qui se flatte lui-même.

Les alternatives : ce qui d'autre aurait pu être fait. Rémesurer avec le calibre de passage. Demander au laboratoire. Attendre une heure. L'agent n'en a considéré aucune, parce qu'aucune n'était un outil qu'il possédait.

Ce dernier point est là où un protocole que la plupart des usines n'ont jamais entendu devient un instrument de gouvernance. Le Model Context Protocol, publié en novembre 2024, est une manière de déclarer ce qu'un agent peut toucher : chaque capacité est un serveur avec un nom, une portée et un identifiant, et l'agent ne peut appeler que ce qui lui a été donné. Chez Vetreria Bosco, l'historien est exposé en lecture seule, le système d'étiquetage est exposé avec une permission de retenue, et les enregistrements d'étalonnage sont un troisième serveur que l'agent n'avait pas jusqu'en juin, c'est pourquoi il n'a pas regardé. La frontière n'est pas dans la requête et pas dans un document de politique. Elle est dans la liste des serveurs, qu'une personne peut lire, et qui dit en langage clair ce que l'agent est capable de faire et, par omission, ce qu'il ne peut pas faire.

Le protocole ne rend pas un agent sûr. Il rend la question posable. Une usine qui ne peut pas lister les outils que son agent peut appeler ne peut pas répondre à la seule question qu'un régulateur, un auditeur, ou un chef d'équipe effrayé posera, qui est : que peut-il nous faire ?

Le dernier instrument est l'équipe rouge. Une fois par trimestre, deux personnes qui n'ont pas construit le système passent une journée à essayer de le faire mal fonctionner : un faux certificat, un enregistrement obsolète, un email plausible, un capteur qui rapporte un nombre qui est cohérent en interne et faux en externe. L'exercice chez Vetreria Bosco en septembre a produit quatre conclusions, trois mineures, et une qui comptait : l'agent accepterait un certificat d'étalonnage de n'importe quel expéditeur, parce que le certificat était un document et le document était un fait. Il n'accepte désormais que de deux adresses nommées et vérifie le certificat par rapport au registre du laboratoire.

## L'objection

L'objection n'est pas que l'agent avait tort. C'est que la réponse à l'erreur a été d'ajouter six règles, un bouton, une réunion mensuelle, un protocole et une équipe rouge, et qu'un système qui a besoin de tout cela est un système qui est devenu plus lent que ce qu'il a remplacé.

Il y a une version de cette objection qui est correcte, et c'est la version où les contrôles sont appliqués à tout. Une retenue qui nécessite deux instruments, une deuxième clé, un canal de désaccord et un examen est une retenue qui prend une heure, et si chaque décision dans une usine prenait une heure, l'usine s'arrêterait. La réponse est que les contrôles ne sont pas uniformes. Ils sont gradués par le prix de l'erreur, ce qui est le même principe que l'enveloppe et le même principe que l'échelle d'autonomie. Un ajustement du taux de tirage de quatre pour cent pendant neuf minutes a besoin d'un journal et rien d'autre. Une retenue sur un lot client a besoin d'un deuxième instrument et d'un nom. Une décision d'arrêter le four a besoin de trois personnes et d'une signature.

La deuxième version de l'objection est celle honnête, et elle vient de Gatti, dans le couloir, après l'examen. « Alors je suis censé lui refaire confiance. »

Il ne l'est pas, et le chapitre serait malhonnête s'il prétendait le contraire. La confiance n'est pas le mécanisme, et une usine qui fonctionne sur la confiance dans un système a simplement déplacé le problème. Le mécanisme est que l'erreur est bornée, visible et réversible : bornée par une enveloppe qui dit ce que l'agent ne peut pas faire, visible dans un journal qu'une personne peut lire en une minute, réversible par un bouton rouge qui a été appuyé lors d'un exercice. L'usine n'a pas décidé de faire confiance à l'agent. Elle a décidé qu'un système qui peut se tromper d'une manière qui est visible, consignée et corrigible en une heure est un meilleur pari qu'un système dont les erreurs sont réparties parmi les habitudes et jamais écrites.

Il y a une dernière chose à dire, et c'est la chose que l'examen a dite tranquillement et n'a pas mise dans le compte rendu. Dans les trois années avant l'agent, l'usine avait eu deux mauvaises expéditions causées par le même calibre et le même jugement humain : un lot libéré qui aurait dû être retenu, trouvé chez le client, crédité. Aucun d'eux n'a produit de réunion, parce qu'aucun n'était la faute de quelqu'un en particulier, et une défaillance qui appartient à tout le monde est une défaillance qui n'appartient à personne. L'erreur de l'agent a produit un examen de deux heures, cinq contrôles et une équipe rouge. Ce n'est pas une raison d'avoir tort. C'est une raison de préférer une erreur qui laisse un document.

Ferrero a gardé l'agent. Elle l'a gardé avec conditions, et elle a dit la phrase que j'ai entendue de chaque directeur d'usine qui a pris cette décision et jamais de celui qui ne l'a pas prise : « Si nous l'éteignons, nous retournons à avoir raison par accident. »

Avoir tort a un prix. Être lent aussi, et le prix d'être lent est payé chaque jour, en petites sommes, par des personnes qui ne voient jamais la facture. Le prochain chapitre met les deux sur la même feuille de calcul et essaie de les additionner.
