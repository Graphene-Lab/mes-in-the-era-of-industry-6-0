# Annexe A --- Un glossaire du nouveau langage

Le vocabulaire des logiciels de fabrication est ancien, emprunté et mal traduit. Ce glossaire définit les termes tels que ce livre les utilise, en langage clair, avec le chapitre où le terme fait son travail.

**Agent.** Un système logiciel auquel on donne un objectif, qu'il décompose en étapes, choisit des outils, agit, observe le résultat et ajuste le plan. Dans ce livre, un agent n'est pas un chatbot avec un prompt plus long. C'est un système avec une autorité dans une enveloppe, une mémoire et un journal.

**AgentBridge.** L'hôte et les plugins qui font fonctionner un agent à l'intérieur d'une entreprise. Il tourne sur le matériel propre de l'entreprise, parle l'API OpenAI aux clients, expose le MCP pour l'interopérabilité, répond au téléphone via SIP, et donne à l'agent des bibliothèques compilées comme outils. C'est le sujet des chapitres 5, 7, 8 et 11.

**API gateway.** La porte unique par laquelle un client accède aux services d'un système. C'est là que l'identité, les limites de taux et l'audit peuvent être appliqués une fois, au lieu de dans chaque service. Chapitre 13.

**As-built record.** Le registre de ce qui a été réellement fabriqué : matériaux, paramètres, machines, personnes, temps, résultats. C'est ce qu'un auditeur demande après coup. Le MES existe pour le produire ; l'argument de ce livre est que le produire ne suffit pas.

**ATO (assemble-to-order).** Une forme de production dans laquelle le produit est construit à partir de modules standards après que la commande du client a fixé la configuration. Chapitre 18.

**B2MML.** Business To Manufacturing Markup Language, l'implémentation XML du vocabulaire ISA-95. C'est ainsi qu'un ERP et un MES peuvent échanger des commandes, des plannings et des rapports sans inventer un dialecte privé.

**Batch record (EBR and MBR).** Le Master Batch Record est la recette approuvée et ses instructions ; l'Electronic Batch Record est le registre signé et continu d'une exécution de celle-ci. Chapitre 15.

**BOM (bill of materials).** La liste des pièces qui entrent dans un produit, organisée par niveaux. Lue vers le haut, elle décrit le produit ; lue vers le bas, elle dit quoi acheter et fabriquer. Dans le travail engineer-to-order, elle appartient à la commande, pas au catalogue. Chapitres 2 et 16.

**Changeover.** Le travail de déplacer une ligne ou une machine d'un produit, format ou code à un autre. Dans la production de gros volumes, c'est l'une des plus grandes pertes contrôlables. Chapitre 14.

**Critical Chain.** Une méthode de planification qui protège les dates qui comptent en concentrant la marge sur la chaîne de tâches dépendantes, plutôt que sur chaque tâche. Chapitre 16.

**Decision envelope.** La limite écrite de ce qu'un agent peut décider sans demander : argent, temps, sécurité, promesse client. C'est un document métier, pas un paramètre logiciel. Chapitres 6 et 27.

**Decision latency.** Le temps entre le moment où un fait devient connaissable et le moment où une décision est prise. C'est la quantité que ce livre place au centre de l'économie. Chapitre 28.

**Digital twin.** Un modèle vivant de l'usine, alimenté par l'usine, utilisé pour essayer une décision avant de la payer. Pas une image 3D. Chapitre 24.

**Dispatch.** Envoyer le prochain travail à une station, un opérateur ou un centre de travail, dans l'ordre que le plan prévoit. Chapitre 10.

**ECN (engineering change notice).** L'acte formel de modifier un design, avec les documents, les pièces et les unités déjà en production tous mis en ligne. Chapitre 16.

**Edge computing.** Traitement sur ou près de la machine, afin qu'une décision puisse être prise en millisecondes et survive à un lien rompu vers le cloud. Chapitres 7 et 9.

**ETO (engineer-to-order).** Une forme de production dans laquelle chaque commande est un projet avec son propre design, BOM, routage et historique. Chapitre 16.

**Genealogy.** La relation parent-enfant entre les matériaux, les composants et les produits finis : quel lot est allé dans quel lot, quel composant dans quelle unité. Chapitres 15, 18 et 19.

**Golden batch.** Le lot dont les conditions ont produit le meilleur résultat, capturé afin que les conditions puissent être reconnues et reproduites. Chapitre 24.

**Historian.** La base de données qui conserve les données de processus horodatées pendant des années, à la fréquence à laquelle l'usine les produit. C'est une mémoire, pas un jugement. Chapitres 1 et 9.

**IEC 62443.** La famille de normes pour la sécurité de l'automatisation industrielle et des systèmes de contrôle. C'est la référence pour la segmentation, les zones, les conduits et le durcissement. Chapitre 7.

**ISA-88 / IEC 61512.** La norme pour le contrôle par lots : recettes, procédures, unités et le modèle qui sépare le produit de l'usine qui le fabrique. C'est la grammaire derrière le Master Batch Record. Chapitre 15.

**ISA-95 / IEC 62264.** La norme qui organise l'usine en niveaux, du processus au niveau zéro à l'ERP au niveau quatre, avec les opérations de fabrication au niveau trois. Publiée en 2000. Chapitres 1 et 2.

**JWT.** JSON Web Token, un jeton signé qui transporte l'identité et les permissions. C'est ainsi qu'un agent peut agir comme un utilisateur d'un ERP sans recevoir la base de données. Chapitre 13.

**Kill switch.** Le contrôle qui arrête immédiatement l'autorité d'un agent, sans négocier et sans attendre un arrêt gracieux. C'est le dernier des cinq contrôles du chapitre 27, et celui qui doit être testé avant d'être nécessaire.

**Knowledge graph.** Une mémoire d'entités et de relations --- commande, matériau, machine, personne, défaut, document --- qui permet à une question de passer d'un symptôme à une cause. Chapitre 25.

**Little's Law.** La relation entre le travail en cours, le débit et le temps de cycle : WIP égal débit fois temps de cycle. Elle transforme une habitude de production en une promesse arithmétique. Chapitres 10 et 28.

**MCP (Model Context Protocol).** Une manière standard pour un modèle d'accéder à des outils et des données en dehors de lui-même. Dans AgentBridge, c'est un canal d'interopérabilité, pas l'architecture interne, et dans ce livre c'est aussi une limite de gouvernance : elle définit ce que l'agent peut toucher. Chapitres 5 et 27.

**MES (manufacturing execution system).** Logiciel qui suit et documente la transformation des matières premières en produits finis, au niveau trois de l'ISA-95. L'acronyme a été créé au début des années 1990. Chapitres 1 et 2.

**MES-Tool.** Le plugin par entreprise qui donne à l'agent des mains dans les propres formats de données, protocoles et documents de cette entreprise. Il est construit après une étude de l'entreprise, pas avant. Chapitre 8.

**MOM (manufacturing operations management).** Le nom collectif des systèmes au niveau trois de l'ISA-95 : MES, systèmes de laboratoire, systèmes d'entrepôt, systèmes de maintenance. C'est ce que la norme appelle la couche avant qu'elle ne devienne un produit. Chapitre 1.

**mTLS (mutual TLS).** Une connexion dans laquelle les deux parties présentent un certificat, de sorte qu'un service sait non seulement que le canal est chiffré mais qui est à l'autre bout. Chapitre 7.

**OEE (overall equipment effectiveness).** Disponibilité fois performance fois qualité. Défini par Seiichi Nakajima en 1982 dans le cadre de la maintenance productive totale. L'affirmation selon laquelle 85 pour cent est « de classe mondiale » est un mythe qu'il vaut mieux retirer. Chapitres 10 et 14.

**OODA loop.** Observe, orient, decide, act : la description de John Boyd de la façon dont un pilote de chasse, ou une usine, transforme une situation changeante en action plus rapidement que l'autre camp. Chapitre 5.

**OPC UA.** La norme de communication industrielle indépendante de la plateforme, publiée en 2006 et standardisée sous le nom IEC 62541. C'est ainsi qu'une usine expose ses données avec un nom et un type, pas seulement un numéro. Chapitre 9.

**PLC (programmable logic controller).** L'ordinateur industriel qui ferme la boucle de contrôle au niveau un, inventé en 1969 pour remplacer les panneaux de relais. Il est rapide, déterministe et délibérément étroit. Chapitre 2.

**Plugin.** Dans AgentBridge, un assembly .NET compilé dans le dossier `Tools/` dont les méthodes deviennent les outils de l'agent. Il est chargé en processus, son interface est dérivée du code, et il peut être ajouté pendant que le système fonctionne. Chapitre 8.

**RAG (retrieval-augmented generation).** Un modèle dans lequel un modèle reçoit une sélection de documents avant de répondre. Il est utile, et ce n'est pas la même chose qu'une mémoire déterministe : la sélection est une seconde inférence, et elle coûte des jetons et du temps. Chapitre 5.

**RAMI 4.0.** L'architecture de référence allemande pour l'Industrie 4.0, publiée sous le nom DIN SPEC 91345 en 2016. Elle donne à la pile un vocabulaire, pas une décision. Chapitre 3.

**Red teaming.** Attaquer délibérément un système, ou ses règles, pour trouver le cas dans lequel il échoue avant qu'un client ne le fasse. Chapitre 27.

**SCADA (supervisory control and data acquisition).** Le système au niveau deux qui supervise un processus et le présente à un opérateur. C'est une salle de contrôle, pas un décideur. Chapitre 1.

**SPC (statistical process control).** L'utilisation de cartes de contrôle, introduites par Walter Shewhart en 1924, pour distinguer un processus qui varie d'un processus qui a changé. Chapitre 14.

**Takt time.** Le rythme imposé par la demande : temps de production disponible divisé par la quantité que le client requiert. Le mot allemand pour la battue d'un métronome. Chapitre 14.

**Tool.** Dans ce livre, l'unité de capacité qu'un agent reçoit : une méthode, une bibliothèque, une permission. Un outil n'est pas un script et pas un point de terminaison ; c'est une fonction que l'agent peut appeler et dont il peut voir le résultat. Chapitres 5 et 8.

**UNS (unified namespace).** Une couche de nommage et de données cohérente à travers l'OT et l'IT, de sorte que chaque signal ait un seul chemin et une seule signification. Chapitre 9.

**WIP (work in progress).** Le matériau qui est entré en production et n'est pas encore devenu des produits finis. Sa quantité est une promesse sur le temps. Chapitres 10 et 17.

**21 CFR Part 11.** La réglementation des États-Unis, émise en 1997, pour les enregistrements électroniques et les signatures électroniques dans la fabrication réglementée. C'est pourquoi un enregistrement de lot électronique a une piste d'audit et une signature. Chapitre 15.
