# Appendice B --- La carte des fonctionnalités


Cette annexe est le bilan. Chaque capacité listée dans le cahier des charges de travail derrière ce livre --- la liste qu'un MES sérieux est censé couvrir --- apparaît ici, avec une description en langage clair et le chapitre où le livre la traite. La carte n'est pas une spécification et ce n'est pas un tableau de bord. C'est un moyen pour le lecteur de passer d'une capacité qui l'intéresse à la partie de l'argument qui en discute.

Un mot sur la forme de la liste. La première partie rassemble les capacités que tout système d'exécution de la fabrication est censé avoir, quoi qu'il produise. La deuxième partie rassemble les capacités qui changent avec la forme de production : une verrerie et une usine pharmaceutique n'ont pas besoin du même MES, et la différence n'est pas une question de degré. La dernière section de la deuxième partie est la conclusion que la liste elle-même implique : il n'existe pas de MES universel, seulement un portefeuille de capacités adaptées à une entreprise.

## Partie I --- Capacités transversales

### Exécution et contrôle de la production

**Planification et ordonnancement détaillés.** Transformer les commandes en une séquence granulaire avec matériaux, capacité, machines, main-d'œuvre et priorité. *Où :* Chapitres 10 et 14.

**Affectation et dispatch des ordres de fabrication.** Envoyer la bonne instruction à la bonne station, opérateur ou centre de travail. *Où :* Chapitres 10 et 17.

**Gestion des encours.** Visibilité en temps réel de l'emplacement réel de chaque commande et de chaque composant. *Où :* Chapitres 10 et 17.

**Gestion des ressources et de la main-d'œuvre.** Allouer machines, équipements, compétences et charge de travail sans surcharger l'un ou l'autre. *Où :* Chapitres 10 et 26.


**Contrôle des documents et des instructions de travail.** Livrer le bon dessin, la bonne procédure et la bonne instruction à chaque opération. *Où :* Chapitres 12 et 26.

**Orchestration de bout en bout.** Coordonner commandes, matériaux, ressources, qualité et machines comme un seul flux. *Où :* Chapitres 10 et 13.


### Qualité et traçabilité

**Gestion de la qualité en cours de processus.** Surveiller les paramètres qualité en temps réel, de la réception des marchandises au test final. *Où :* Chapitres 14 et 19.

**Suivi et traçabilité, généalogie.** Lier chaque composant, par lot, numéro de série ou batch, aux opérations, machines, personnes et paramètres. *Où :* Chapitres 15, 18 et 19.

**Reconstitution complète de l'historique du produit.** Soutenir les rappels, la conformité réglementaire et l'analyse des causes profondes à partir des enregistrements. *Où :* Chapitres 15 et 19.

**Qualité prédictive.** Détecter les préconditions ou les schémas anormaux avant que le défaut n'apparaisse. *Où :* Chapitres 18 et 22.


**Gestion de la qualité par corrélation.** Trouver les relations entre les paramètres de processus qui précèdent un défaut. *Où :* Chapitres 22 et 25.


### Intégration système et orchestration

**Intégration bidirectionnelle ERP.** Recevoir les ordres de production et retourner les consommations, l'avancement, la qualité et les coûts. *Où :* Chapitre 13.

**Connectivité aux systèmes de terrain (OT).** Interfacer avec les automates programmables, SCADA, capteurs IoT et machines. *Où :* Chapitre 9.

**APIs et interopérabilité.** Interfaces RESTful vers PLM, chaîne d'approvisionnement, automatisation et autres composants. *Où :* Chapitres 9 et 13.

**Hub de données de production.** Un seul endroit où les données et la documentation de production sont collectées et distribuées. *Où :* Chapitres 7 et 9.


**Configurabilité, low-code et no-code.** Adapter les flux, les règles et les interfaces sans projet logiciel à chaque fois. *Où :* Chapitres 8 et 21.

**Interopérabilité et composabilité.** Intégration modulaire dans des écosystèmes IT et OT complexes. *Où :* Chapitres 8 et 13.


### Données, analytique et performance

**Collecte automatisée de données.** Acquisition continue des données de production, d'état machine et de processus. *Où :* Chapitre 9.

**Analyse en temps réel.** Tableaux de bord et rapports mis à jour assez rapidement pour agir. *Où :* Chapitres 10 et 25.

**Calcul de l'OEE.** Disponibilité fois performance fois qualité, calculé automatiquement. *Où :* Chapitres 10 et 14.

**Tableaux de bord et rapports en temps réel.** KPI, statut des commandes et performance de production visibles à mesure qu'ils évoluent. *Où :* Chapitres 10 et 25.


**Analytique avancée et prédictive.** Utiliser l'historique et les modèles pour dire ce qui est susceptible d'arriver ensuite. *Où :* Chapitres 22 et 25.

**Analytique prescriptive et de processus.** Identifier les goulots d'étranglement et prescrire l'action qui les supprime. *Où :* Chapitre 25.

**Intelligence de processus.** Analyser le processus tel qu'il est réellement exécuté et le comparer avec la conception. *Où :* Chapitre 25.

**Graphe de connaissances et tissu de données.** Liens sémantiques entre commandes, matériaux, machines, personnes et défauts. *Où :* Chapitre 25.


**Accès aux données en langage naturel.** Interroger le MES, l'historien et l'analytique avec des mots ordinaires. *Où :* Chapitre 25.

**Génération automatique de rapports et d'interface utilisateur.** Produire le rapport opérationnel ou le tableau de bord qu'une question nécessite. *Où :* Chapitres 12 et 25.


### Maintenance et gestion des actifs

**Gestion de la maintenance.** Planifier le travail préventif, émettre des demandes et enregistrer les interventions. *Où :* Chapitres 14 et 20.

**Surveillance de l'état des machines.** Détecter les arrêts et leur impact en temps réel. *Où :* Chapitres 10 et 20.

**Maintenance prédictive et prescriptive.** Prévoir une défaillance et nommer l'action corrective. *Où :* Chapitre 20.


### Intelligence artificielle, apprentissage automatique et IA agente

**Intégration de l'IA et de l'apprentissage automatique.** Automatiser la configuration, optimiser les processus et analyser ce qui vient ensuite. *Où :* Chapitres 8 et 22.

**Agents IA autonomes.** Accepter un objectif, le décomposer, choisir des outils, agir et ajuster le plan. *Où :* Chapitres 5 et 10.

**Studio d'agents et orchestration multi-agents.** Distribuer des agents préconfigurés ou personnalisés sur des flux de travail complexes. *Où :* Chapitres 10 et 27.

**Configuration assistée par LLM.** Générer des instructions de travail et des configurations à partir de documents existants. *Où :* Chapitres 8 et 29.


**Protocole de contexte de modèle comme gouvernance de l'IA.** Définir les limites de responsabilité, la supervision humaine et l'auditabilité. *Où :* Chapitre 27.

**Observabilité et transparence de l'IA.** Tracer les sources d'une décision et sa marge de confiance. *Où :* Chapitre 27.


### Jumeau numérique et simulation

**Jumeau numérique comme hub de données central.** Un modèle vivant du processus pour une analyse et une optimisation continues. *Où :* Chapitre 24.

**Simulation what-if.** Tester des scénarios alternatifs, des mélanges de produits et des défaillances simulées. *Où :* Chapitre 24.

**Réplication du golden batch.** Trouver et reproduire les conditions d'un batch optimal. *Où :* Chapitre 24.

**Formation immersive.** Environnements de jumeau numérique en AR et VR pour des procédures complexes. *Où :* Chapitre 26.


### IIoT, edge computing et connectivité avancée

**Traitement en périphérie pour une latence ultra-faible.** Exécuter des modèles et une logique de contrôle à la machine, pas dans le cloud. *Où :* Chapitres 7 et 9.

**Espace de noms unifié et streaming.** Une seule couche de données cohérente et en temps réel entre OT et IT, avec une seule connexion au broker. *Où :* Chapitre 9.

**5G et réseaux industriels avancés.** 5G privée, OPC UA et MQTT comme transport de l'usine. *Où :* Chapitre 9.

**Contexte sémantique et graphe de connaissances.** Organiser les données par relation, et pas seulement par la hiérarchie ISA-95. *Où :* Chapitres 9 et 25.


**Architecture cloud-native et conteneurisée.** Déploiement sur Kubernetes, haute disponibilité, mises à jour simplifiées. *Où :* Chapitre 7.

**Déploiement hybride edge-cloud.** Fonctions critiques sur site, analytique dans le cloud. *Où :* Chapitre 7.


### Réalité augmentée, XR et support opérateur

**Instructions de travail AR étape par étape.** Instructions visuelles superposées sur la machine, les deux mains libres. *Où :* Chapitre 26.

**Navigation et localisation des matériaux.** Guider l'opérateur jusqu'à la position exacte d'un composant. *Où :* Chapitre 26.

**Visualisation de données de processus en AR.** Superposer des données en direct sur l'équipement ou la pièce. *Où :* Chapitre 26.

**Formation immersive XR.** Formation sur des procédures complexes et des scénarios d'urgence en réalité étendue. *Où :* Chapitre 26.


### Architecture logicielle, composabilité et low-code

**Architectures cloud et SaaS.** Scalabilité, accès distant et coût de démarrage réduit. *Où :* Chapitre 7.

**Modularité et composabilité.** Implémenter uniquement les fonctions nécessaires et les intégrer dans l'écosystème existant. *Où :* Chapitre 8.

**Composabilité et microservices.** Assembler et reconfigurer des services indépendants via des API ouvertes. *Où :* Chapitres 8 et 13.

**Extensibilité low-code et no-code.** Permettre aux utilisateurs métier de modifier les interfaces, les flux et la logique. *Où :* Chapitres 21 et 29.


**Support multi-sites et centralisation.** Gérer les processus et les données maîtres sur plusieurs usines. *Où :* Chapitres 20 et 21.


### Sécurité et gouvernance

**Sécurité par conception.** Sécurité architecturale, segmentation de domaine et DevSecOps. *Où :* Chapitres 7 et 27.

**Mutual TLS.** Authentification mutuelle entre services. *Où :* Chapitre 7.

**Cyber durcissement et certification.** Conformité avec IEC 62443-4-1 et mises à jour simplifiées. *Où :* Chapitres 7 et 27.

**Gouvernance de l'IA et supervision humaine.** Garde-fous, auditabilité et une trace de chaque décision. *Où :* Chapitre 27.


### Durabilité et production centrée sur l'humain

**Suivi du carbone et de l'énergie.** Consommation et émissions par processus ou par produit. *Où :* Chapitre 23.

**Optimisation énergétique consciente du contexte.** Intensité énergétique analysée par batch, unité ou quart, et actionnée. *Où :* Chapitre 23.

**Optimisation basée sur des métriques humaines.** Recommandations qui tiennent compte du bien-être et de la charge cognitive. *Où :* Chapitres 23 et 26.

**Jumeau numérique humain avec données cognitives.** Planification neuroergonomique à partir d'un modèle de la charge de la personne. *Où :* Chapitre 26.


**Réduction de la charge cognitive par des interfaces contextuelles.** Montrer moins, au bon moment, sous la bonne forme. *Où :* Chapitre 26.

**Interfaces inclusives et adaptatives.** HMI qui prend en compte les différences d'âge, de capacité et de neurotype. *Où :* Chapitre 26.


## Partie II --- Capacités par forme de production

### A. Production répétitive à haut volume

**Takt time et équilibrage de ligne.** Calculer le rythme que la demande impose et vérifier que chaque station reste dans ce rythme. *Où :* Chapitre 14.

**OEE orienté vers les arrêts et les changements de série.** Concentrer l'amélioration sur les arrêts et les pertes de vitesse, et non sur la variabilité du produit. *Où :* Chapitre 14.

**Qualité comme stabilité de processus (SPC en ligne).** Détecter une dérive avant qu'elle ne produise des rebuts en volume. *Où :* Chapitre 14.

**Maintenance prédictive pour la continuité de ligne.** Anticiper la défaillance qui arrêterait toute la ligne. *Où :* Chapitres 14 et 20.


**Gestion des changements de format et de code.** Rendre le changement rapide, codifié et sans erreurs de réglage. *Où :* Chapitre 14.

**Traçabilité des flux plutôt que traçabilité de projet.** Généalogie au niveau du lot ou de la tranche horaire, sans sérialiser chaque pièce. *Où :* Chapitres 14 et 19.


### B. Production par procédé et par batch

**Recette et Master Batch Record.** La spécification approuvée : matériaux, équipements, paramètres, échantillonnage, instructions. *Où :* Chapitre 15.

**Dossier de batch électronique.** Un enregistrement continu, signé numériquement, de chaque événement de la vie du batch. *Où :* Chapitre 15.

**Non-conformité et blocage automatique.** Bloquer un batch dès qu'un paramètre quitte sa plage validée. *Où :* Chapitre 15.

**Traçabilité des lots et des composants critiques.** Lier les lots de matières premières, les paramètres de processus et les caractéristiques du produit fini. *Où :* Chapitre 15.


**Capacité fixe et goulots d'étranglement de l'usine.** Planifier les batches dans la disponibilité réelle des réacteurs et des lignes. *Où :* Chapitre 15.

**LIMS et intégration laboratoire.** Intégrer les résultats analytiques dans le dossier de batch, de manière traçable. *Où :* Chapitre 15.


### C. Production par projet et engineer-to-order

**Une commande, une nomenclature.** Une nomenclature spécifique à la commande, révisée à mesure que le projet évolue. *Où :* Chapitre 16.

**Cycle de vie du projet par phase, sous-ensemble et opération.** Suivre l'avancement par l'ingénierie, la fabrication, l'assemblage et les tests. *Où :* Chapitre 16.

**Gestion des modifications d'ingénierie en temps réel.** Rendre une modification de conception opérationnelle immédiatement, avec traçabilité document-pièce. *Où :* Chapitre 16.

**Planification à capacité finie et conflits de projet.** Allouer les ressources rares par priorité, échéance, dépendance et risque. *Où :* Chapitre 16.


**Contrôle des coûts de projet en temps réel.** Attribuer matériaux, main-d'œuvre, sous-traitance et énergie au projet, et voir la dérive tôt. *Où :* Chapitre 16.

**Documentation technique comme source unique de vérité.** Dessins, spécifications et procédures de test liés à l'unité en construction. *Où :* Chapitre 16.

**Gestion de la Critical Chain.** Protéger les dates critiques sous incertitude structurelle plutôt que d'optimiser le rythme de ligne. *Où :* Chapitre 16.

**Sérialisation native des unités.** Chaque machine ou usine est une entité sérialisée avec un historique complet. *Où :* Chapitre 16.


### D. Production en atelier et grande variété, petits volumes

**Variabilité par tâche et par ressource.** Performance distinguée par tâche, par machine et par la combinaison. *Où :* Chapitre 17.

**Routage détaillé et changements fréquents.** Séquences complexes, opérations externes, changements d'outils et de réglages structurés. *Où :* Chapitre 17.

**Ordonnancement à capacité finie sous fragmentation.** Allouer différentes tâches à des ressources partagées sous contraintes de précédence, d'outillage et de réglage. *Où :* Chapitre 17.

**Traçabilité des tâches et des numéros de série.** Reconstituer l'historique de chaque pièce ou tâche, y compris les opérations sous-traitées. *Où :* Chapitre 17.


**Documentation par code.** Livrer le bon dessin, le programme CN et l'instruction à chaque opération. *Où :* Chapitre 17.

**Visibilité sur les encours fragmentés.** Voir où en est chaque tâche dans un flux qui n'est pas une ligne. *Où :* Chapitre 17.


### E. Production assemble-to-order et configurée

**Configuration traduite en instructions de travail.** Transformer les options de niveau ERP en instructions, réglages et séquences spécifiques à la variante. *Où :* Chapitre 18.

**Composants sérialisés et généalogie au niveau du composant.** Tracer le composant critique, et pas seulement le lot, pour la conformité et les rappels. *Où :* Chapitre 18.

**Modifications d'ingénierie fréquentes et cycles de vie courts.** Absorber rapidement les nouvelles révisions et raccourcir l'introduction de nouveaux produits. *Où :* Chapitre 18.

**Équilibrage de ligne multi-modèle.** Faire fonctionner différentes variantes en séquence sans perdre le rythme. *Où :* Chapitre 18.


**Contrôle qualité au niveau de la variante.** Appliquer les tolérances et les règles d'acceptation qui appartiennent à cette configuration. *Où :* Chapitre 18.


### F. Le MES comme un costume sur mesure

**Pas de MES universel.** Les mêmes capacités ont un poids différent selon les formes de production. *Où :* Chapitre 8.

**Sélection par forme de production.** Le haut volume veut la stabilité, le takt et le SPC en ligne ; le travail par projet veut la nomenclature par commande, les coûts et le contrôle des modifications. *Où :* Chapitres 14 à 18.

**Un portefeuille, pas une liste de contrôle.** Choisir et pondérer les capacités au lieu d'acheter tout le catalogue. *Où :* Chapitres 8 et 29.


## Ce que la carte montre

Lisez la troisième colonne et un motif apparaît. Les capacités ne sont pas réparties uniformément. Un petit nombre de chapitres --- 8, 9, 10, 13, 25 et 27 --- portent l'architecture, parce que l'architecture est là où les capacités sont rendues possibles. Les dix usines portent le reste, parce qu'une capacité n'est réelle que lorsqu'une usine l'utilise par une mauvaise nuit.

La carte montre aussi ce que la liste ne peut pas montrer : aucune de ces capacités, seule, ne décide de quoi que ce soit. Un planning est une proposition. Une traçabilité est une mémoire. Un OEE est un score. La décision est l'acte qui les transforme en production, et l'acte est ce dont ce livre a parlé.

Les deux entrées architecturales que la première édition avait laissées implicites sont maintenant traitées dans leurs propres sections : *Agent studio and multi-agent orchestration* dans **One Agent or Several** (Chapitre 10), et *Composability and microservices* dans **The Parts That Can Be Replaced** (Chapitre 13). L'index y pointe parce que la distinction entre un agent et plusieurs, et entre un plugin et un service, est architecturale, et non cosmétique.
