# Appendice C --- Les Quatre-vingt-dix premiers jours

Une usine qui décide de passer d'un MES qui enregistre à un agent qui décide ne commence pas par un bon de commande. Elle commence par une étude, et l'étude est peu coûteuse, et c'est la seule partie du projet qui ne peut pas être récupérée si elle est mal faite. Cette appendice est la version honnête la plus courte de la méthode. Elle est écrite pour la personne qui devra la mettre en œuvre.

## Les dix règles

1. **Étudiez l'entreprise avant de choisir l'outil.** Une usine qui fabrique deux mille verres par heure et une usine qui fabrique une machine tous les trois mois n'ont pas besoin des mêmes décisions, et donc pas du même logiciel.
2. **Inventoriez les décisions, pas les données.** Pour chaque décision : qui la prend, à quelle fréquence, avec quelles informations, combien de temps cela prend, et combien cela coûte lorsqu'elle est tardive. La liste contient généralement entre quarante et quatre-vingts éléments. C'est le véritable cahier des charges.
3. **Choisissez trois décisions pour la première enveloppe.** Elles doivent être fréquentes, mesurables, réversibles et coûteuses lorsqu'elles sont tardives. Un changement de série, un réordonnancement, un blocage qualité. Pas une dépense en capital, pas un verrou de sécurité, pas un contrat client.
4. **Rédigez l'enveloppe sur une page.** Argent, temps, sécurité, promesse client. Ce que l'agent peut faire, ce qui nécessite une seconde clé, ce qui est interdit. Si cela ne tient pas sur une page, ce n'est pas une enveloppe ; c'est un manuel de politique.
5. **Construisez le plus petit outil capable d'agir.** Un seul plugin, les formats propres à l'entreprise, les trois décisions. Résistez au document de spécifications de quatre cents pages ; il fige l'entreprise au moment de l'étude.
6. **Faites fonctionner en mode shadow pendant au moins deux semaines.** L'agent décide, un humain agit, et les deux décisions sont comparées. Le premier désaccord est le document le plus précieux que le projet produira.
7. **Mesurez la décision, pas le logiciel.** Temps entre l'événement et la décision, temps entre la décision et l'action, coût de l'action, coût du contre-factuel. Si les chiffres ne bougent pas, le projet n'a pas commencé.
8. **Donnez l'enveloppe au chef d'équipe, pas à l'agent.** L'autorité informelle du chef d'équipe est là où réside la véritable connaissance de l'usine. Si l'agent la menace, l'usine vaincra l'agent en silence.
9. **Gardez un humain dans la boucle pour les exceptions.** L'agent escalade ce qu'il ne peut pas décider. La liste d'escalade est un document vivant ; révisez-la chaque mois.
10. **Révisez à quatre-vingt-dix jours, et soyez prêt à retirer une décision de l'enveloppe.** L'autonomie se mérite et peut être retirée. Une usine qui ne peut pas la retirer n'a pas conçu de gouvernance ; elle a conçu une dépendance.

## L'étude, en une semaine

**Jour un.** Parcourez l'usine avec le responsable de production. Posez une question à chaque poste : que décidez-vous ici, et de quoi avez-vous besoin pour le décider ? Notez les réponses avec les mots de l'usine, pas avec des mots de logiciel.

**Jour deux.** Asseyez-vous avec le planificateur pour un cycle de planification complet. Observez ce que le système propose et ce que le planificateur modifie. Chaque modification est une décision que le système n'a pas pu prendre, et chaque modification est un candidat pour l'outil.

**Jour trois.** Asseyez-vous avec le responsable qualité et le planificateur de maintenance. Demandez les dix dernières non-conformités et les dix derniers arrêts non planifiés. Pour chacun, reconstruisez la chronologie : quand le premier signal est-il apparu, quand quelqu'un l'a-t-il remarqué, quand la décision a-t-elle été prise, qu'a-t-elle coûté.

**Jour quatre.** Lisez les données. Pas les tableaux de bord : les tags, les protocoles, l'historien, les taux d'échantillonnage. Comptez combien de tags ont un propriétaire, une unité et une signification. Ce nombre est généralement inférieur à ce que l'usine s'attend, et il détermine la taille de l'intégration.

**Jour cinq.** Rédigez l'inventaire des décisions et la première enveloppe. Présentez les deux au directeur d'usine et au propriétaire en une heure. S'ils sont en désaccord avec l'inventaire, l'inventaire est erroné, car ils connaissent l'usine et vous non.

## Les trois invites qui démarrent une usine

La première invite est une question : *Qu'est-ce qui est en retard, et pourquoi ?* Elle apprend à l'agent à lire le carnet de commandes, le planning et l'usine, et elle produit une réponse qu'un humain peut vérifier contre ce qu'il sait déjà.

La deuxième invite est une proposition : *Que feriez-vous ?* Elle demande une décision, avec des alternatives et des coûts, sans l'autorité d'agir. C'est le mode shadow dans sa forme la plus pure, et c'est là que l'enveloppe est testée.

La troisième invite est une instruction : *Faites-le, et dites-le-moi.* C'est le premier transfert d'autorité, et il doit être accordé pour une décision, pendant une semaine, avec une révision à la fin. Si la révision est bonne, l'enveloppe grandit. Si elle ne l'est pas, la décision revient à un humain et la raison est écrite.

## Le tableau de bord du pilote

Six chiffres, mesurés avant le pilote et à la fin de celui-ci, dans les mêmes unités et à partir de la même source. Si un chiffre ne peut pas être mesuré avant le pilote, il ne peut pas être revendiqué après.

| Mesure | Ce qu'elle compte | Cible typique |
| :--- | :--- | :--- |
| Latence de décision | Minutes entre le premier signal et la décision, pour les trois décisions de l'enveloppe. | Réduite de moitié |
| Rebuts et retravail | Unités ou kilogrammes pour mille, avec les codes de raison inchangés. | En baisse de 10 à 20 pour cent |
| Respect du planning | Commandes terminées à la date promise, sans override manuel. | En hausse de 5 à 10 points |
| Heures supplémentaires | Heures payées en dehors du plan, par cause. | Stable ou en baisse |
| Escalades | Décisions envoyées à un humain, par raison, par semaine. | Stable ou en baisse, jamais zéro |
| Overrides | Décisions qu'un humain a annulées, avec la raison. | En baisse, et chacune révisée |

Les deux dernières sont celles qui disent la vérité. Un pilote sans escalades a une enveloppe trop étroite ou un journal incomplet. Un pilote sans overrides a soit un très bon agent, soit une usine qui a cessé de vérifier.

## La réunion de révision

Quatre-vingt-dix minutes, cinq personnes, une page. La page contient les six chiffres, les trois décisions, les overrides et les escalades. La réunion répond à quatre questions, dans cet ordre.

1. Quelle décision l'agent a-t-il mieux prise que nous ne l'aurions fait, et quelle est la preuve ?
2. Quelle décision a-t-il prise moins bien, et qu'avons-nous appris sur l'enveloppe ?
3. Quelle décision devrait entrer dans l'enveloppe ensuite, et laquelle devrait en sortir ?
4. Qu'est-ce que l'usine a cessé de faire, et qui l'a remarqué ?

La quatrième question est celle qui prédit si le changement survivra. Une usine qui a cessé de faire quelque chose --- cessé d'imprimer le rapport de quart, cessé d'appeler le technicien à trois heures du matin, cessé de réconcilier deux tableurs --- a changé une habitude, et une habitude changée est la seule preuve qu'un système a été adopté. Une usine qui a ajouté un système et n'a rien changé a acheté un tableau de bord avec un abonnement.

## Les questions à poser à un directeur d'usine

- Quelles trois décisions, si elles étaient prises quatre heures plus tôt, auraient permis d'économiser le plus d'argent l'année dernière ?
- Que savez-vous à 6h40 du matin que le système ne sait pas ?
- Quels rapports imprimez-vous, signez et archivez, et qui les lit ?
- Quand la ligne s'arrête, qui décide quoi faire, et comment le savent-ils ?
- Quelle promesse client briseriez-vous avant de briser une règle de sécurité ?
- Que ne laisseriez-vous jamais un système décider, même s'il avait raison à chaque fois ?
- Qui dans cette usine perdra de l'autorité si cela fonctionne, et que gagnera-t-il ?

La dernière question est celle qui décide du projet. La technologie est la partie facile. Le transfert d'autorité est le travail, et il se fait une décision à la fois, en toute transparence, avec un journal et une raison.
