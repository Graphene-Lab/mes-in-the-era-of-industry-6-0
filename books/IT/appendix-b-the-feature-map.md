# Appendice B --- La Mappa delle Funzionalità


Questa appendice è il rendiconto. Ogni funzionalità elencata nel brief di lavoro dietro questo libro --- l'elenco che un MES serio è tenuto a coprire --- appare qui, con una descrizione in linguaggio semplice e il capitolo in cui il libro la tratta. La mappa non è una specifica e non è una scheda di valutazione. È un modo per il lettore di passare da una funzionalità che gli sta a cuore alla parte dell'argomento che la discute.

Una parola sulla forma dell'elenco. La prima parte raccoglie le funzionalità che qualsiasi sistema di esecuzione della produzione è tenuto ad avere, qualunque cosa produca. La seconda parte raccoglie le funzionalità che cambiano con la forma di produzione: una vetreria e uno stabilimento farmaceutico non hanno bisogno dello stesso MES, e la differenza non è una questione di grado. L'ultima sezione della seconda parte è la conclusione che l'elenco stesso implica: non esiste un MES universale, solo un portafoglio di funzionalità adattato a un'azienda.

## Parte I --- Funzionalità trasversali

### Esecuzione e controllo della produzione

**Pianificazione e schedulazione dettagliate.** Trasformare gli ordini in una sequenza granulare con materiali, capacità, macchine, manodopera e priorità. *Dove:* Capitoli 10 e 14.

**Assegnazione e spedizione degli ordini di lavoro.** Inviare l'istruzione giusta alla stazione, all'operatore o al centro di lavoro giusto. *Dove:* Capitoli 10 e 17.

**Gestione del work-in-progress.** Visibilità in tempo reale di dove si trovano effettivamente ogni ordine e ogni componente. *Dove:* Capitoli 10 e 17.

**Gestione delle risorse e della manodopera.** Allocare macchine, attrezzature, competenze e carico di lavoro senza sovraccaricare nessuno dei due. *Dove:* Capitoli 10 e 26.


**Controllo dei documenti e delle istruzioni di lavoro.** Consegnare il disegno, la procedura e l'istruzione corretti a ogni operazione. *Dove:* Capitoli 12 e 26.

**Orchestrazione end-to-end.** Coordinare ordini, materiali, risorse, qualità e macchine come un unico flusso. *Dove:* Capitoli 10 e 13.


### Qualità e tracciabilità

**Gestione della qualità in-process.** Monitorare i parametri di qualità in tempo reale, dalla ricezione merci al test finale. *Dove:* Capitoli 14 e 19.

**Track and trace, genealogia.** Collegare ogni componente, per lotto, numero di serie o batch, a operazioni, macchine, persone e parametri. *Dove:* Capitoli 15, 18 e 19.

**Ricostruzione completa della storia del prodotto.** Supportare richiami, conformità normativa e analisi delle cause radice a partire dal registro. *Dove:* Capitoli 15 e 19.

**Qualità predittiva.** Rilevare le precondizioni o i modelli anomali prima che il difetto appaia. *Dove:* Capitoli 18 e 22.


**Gestione della qualità basata sulla correlazione.** Trovare le relazioni tra i parametri di processo che precedono un difetto. *Dove:* Capitoli 22 e 25.


### Integrazione e orchestrazione del sistema

**Integrazione bidirezionale con l'ERP.** Ricevere ordini di produzione e restituire consumi, avanzamento, qualità e costi. *Dove:* Capitolo 13.

**Connettività ai sistemi di campo (OT).** Interfacciarsi con PLC, SCADA, sensori IoT e macchine. *Dove:* Capitolo 9.

**API e interoperabilità.** Interfacce RESTful verso PLM, supply chain, automazione e altri componenti. *Dove:* Capitoli 9 e 13.

**Hub dei dati di produzione.** Un unico luogo in cui i dati e la documentazione di produzione vengono raccolti e distribuiti. *Dove:* Capitoli 7 e 9.


**Configurabilità, low-code e no-code.** Adattare flussi, regole e interfacce senza un progetto software ogni volta. *Dove:* Capitoli 8 e 21.

**Interoperabilità e composabilità.** Integrazione modulare in ecosistemi IT e OT complessi. *Dove:* Capitoli 8 e 13.


### Dati, analisi e performance

**Raccolta automatizzata dei dati.** Acquisizione continua di dati di produzione, stato macchina e dati di processo. *Dove:* Capitolo 9.

**Analisi in tempo reale.** Dashboard e report aggiornati abbastanza velocemente da poter agire. *Dove:* Capitoli 10 e 25.

**Calcolo dell'OEE.** Disponibilità per performance per qualità, calcolato automaticamente. *Dove:* Capitoli 10 e 14.

**Dashboard e report in tempo reale.** KPI, stato degli ordini e performance di produzione visibili mentre cambiano. *Dove:* Capitoli 10 e 25.


**Analisi avanzata e predittiva.** Usare la storia e i modelli per dire cosa è probabile che accada dopo. *Dove:* Capitoli 22 e 25.

**Analisi prescrittiva e di processo.** Identificare i colli di bottiglia e prescrivere l'azione che li rimuove. *Dove:* Capitolo 25.

**Intelligenza di processo.** Estrazione del processo così come viene effettivamente eseguito e confronto con il progetto. *Dove:* Capitolo 25.

**Knowledge graph e data fabric.** Link semantici tra ordini, materiali, macchine, persone e difetti. *Dove:* Capitolo 25.


**Accesso ai dati in linguaggio naturale.** Chiedere al MES, allo storico e all'analisi con parole comuni. *Dove:* Capitolo 25.

**Generazione automatica di report e UI.** Produrre il report operativo o la dashboard di cui una domanda ha bisogno. *Dove:* Capitoli 12 e 25.


### Manutenzione e gestione degli asset

**Gestione della manutenzione.** Pianificare lavori preventivi, sollevare richieste e registrare interventi. *Dove:* Capitoli 14 e 20.

**Monitoraggio dello stato macchina.** Rilevare fermi e il loro impatto in tempo reale. *Dove:* Capitoli 10 e 20.

**Manutenzione predittiva e prescrittiva.** Prevedere un guasto e indicare l'azione correttiva. *Dove:* Capitolo 20.


### Intelligenza artificiale, machine learning e AI agentica

**Integrazione di AI e machine learning.** Automatizzare la configurazione, ottimizzare i processi e analizzare cosa arriva dopo. *Dove:* Capitoli 8 e 22.

**Agenti AI autonomi.** Accettare un obiettivo, scomporlo, scegliere strumenti, agire e aggiustare il piano. *Dove:* Capitoli 5 e 10.

**Agent studio e orchestrazione multi-agente.** Distribuire agenti preconfigurati o personalizzati su flussi di lavoro complessi. *Dove:* Capitoli 10 e 27.

**Configurazione assistita da LLM.** Generare istruzioni di lavoro e configurazione da documenti esistenti. *Dove:* Capitoli 8 e 29.


**Model Context Protocol come governance dell'AI.** Definire confini di responsabilità, supervisione umana e auditabilità. *Dove:* Capitolo 27.

**Osservabilità e trasparenza dell'AI.** Tracciare le fonti di una decisione e il suo margine di confidenza. *Dove:* Capitolo 27.


### Gemello digitale e simulazione

**Gemello digitale come hub dati centrale.** Un modello vivente del processo per analisi e ottimizzazione continue. *Dove:* Capitolo 24.

**Simulazione what-if.** Testare scenari alternativi, mix di prodotti e guasti simulati. *Dove:* Capitolo 24.

**Replicazione del golden batch.** Trovare e riprodurre le condizioni di un lotto ottimale. *Dove:* Capitolo 24.

**Formazione immersiva.** Ambienti di gemello digitale in AR e VR per procedure complesse. *Dove:* Capitolo 26.


### IIoT, edge computing e connettività avanzata

**Elaborazione edge per ultra-bassa latenza.** Eseguire modelli e logica di controllo alla macchina, non nel cloud. *Dove:* Capitoli 7 e 9.

**Unified namespace e streaming.** Un unico livello dati coerente e in tempo reale tra OT e IT, con una sola connessione al broker. *Dove:* Capitolo 9.

**5G e reti industriali avanzate.** 5G privato, OPC UA e MQTT come trasporto dello stabilimento. *Dove:* Capitolo 9.

**Contesto semantico e knowledge graph.** Organizzare i dati per relazione, non solo per la gerarchia ISA-95. *Dove:* Capitoli 9 e 25.


**Architettura cloud-native e containerizzata.** Deployment su Kubernetes, alta disponibilità, aggiornamenti semplificati. *Dove:* Capitolo 7.

**Deployment ibrido edge-cloud.** Funzioni critiche on-premise, analisi nel cloud. *Dove:* Capitolo 7.


### Realtà aumentata, XR e supporto all'operatore

**Istruzioni di lavoro AR passo dopo passo.** Istruzioni visive sovrapposte alla macchina, con entrambe le mani libere. *Dove:* Capitolo 26.

**Navigazione e localizzazione dei materiali.** Guidare l'operatore alla posizione esatta di un componente. *Dove:* Capitolo 26.

**Visualizzazione dei dati di processo in AR.** Sovrapporre dati live all'attrezzatura o al pezzo. *Dove:* Capitolo 26.

**Formazione XR immersiva.** Formazione su procedure complesse e scenari di emergenza in realtà estesa. *Dove:* Capitolo 26.


### Architettura software, composabilità e low-code

**Architetture cloud e SaaS.** Scalabilità, accesso remoto e costi di avvio inferiori. *Dove:* Capitolo 7.

**Modularità e composabilità.** Implementare solo le funzioni necessarie e integrarle nell'ecosistema esistente. *Dove:* Capitolo 8.

**Composabilità e microservices.** Assemblare e riconfigurare servizi indipendenti tramite API aperte. *Dove:* Capitoli 8 e 13.

**Estensibilità low-code e no-code.** Permettere agli utenti business di modificare interfacce, flussi e logica. *Dove:* Capitoli 21 e 29.


**Supporto multi-sito e centralizzazione.** Gestire processi e dati anagrafici su più stabilimenti. *Dove:* Capitoli 20 e 21.


### Sicurezza e governance

**Security by design.** Sicurezza architetturale, segmentazione di dominio e DevSecOps. *Dove:* Capitoli 7 e 27.

**Mutual TLS.** Autenticazione reciproca tra servizi. *Dove:* Capitolo 7.

**Cyber hardening e certificazione.** Conformità con IEC 62443-4-1 e aggiornamenti semplificati. *Dove:* Capitoli 7 e 27.

**Governance dell'AI e supervisione umana.** Guardrail, auditabilità e una traccia di ogni decisione. *Dove:* Capitolo 27.


### Sostenibilità e produzione incentrata sull'uomo

**Monitoraggio del carbonio e dell'energia.** Consumi ed emissioni per processo o per prodotto. *Dove:* Capitolo 23.

**Ottimizzazione energetica consapevole del contesto.** Intensità energetica analizzata per lotto, unità o turno, e agita di conseguenza. *Dove:* Capitolo 23.

**Ottimizzazione basata su metriche umane.** Raccomandazioni che tengono conto del benessere e del carico cognitivo. *Dove:* Capitoli 23 e 26.

**Gemello digitale umano con dati cognitivi.** Pianificazione neuroergonomica a partire da un modello del carico della persona. *Dove:* Capitolo 26.


**Riduzione del carico cognitivo tramite interfacce contestuali.** Mostrare meno, al momento giusto, nella forma giusta. *Dove:* Capitolo 26.

**Interfacce inclusive e adattive.** HMI che accoglie differenze di età, abilità e neurotipo. *Dove:* Capitolo 26.


## Parte II --- Funzionalità per forma di produzione

### A. Produzione ripetitiva ad alto volume

**Takt time e bilanciamento di linea.** Calcolare il ritmo che la domanda impone e verificare che ogni stazione vi rimanga dentro. *Dove:* Capitolo 14.

**OEE orientato a fermi e cambi formato.** Concentrare il miglioramento su fermi e perdite di velocità, non sulla variabilità del prodotto. *Dove:* Capitolo 14.

**Qualità come stabilità di processo (SPC in linea).** Cogliere una deriva prima che produca scarti su larga scala. *Dove:* Capitolo 14.

**Manutenzione predittiva per la continuità di linea.** Anticipare il guasto che fermerebbe l'intera linea. *Dove:* Capitoli 14 e 20.


**Gestione del cambio formato e del cambio codice.** Rendere il cambio veloce, codificato e privo di errori di impostazione. *Dove:* Capitolo 14.

**Tracciabilità del flusso piuttosto che tracciabilità di progetto.** Genealogia a livello di lotto o fascia oraria, senza serializzare ogni pezzo. *Dove:* Capitoli 14 e 19.


### B. Produzione di processo e a lotti

**Ricetta e Master Batch Record.** La specifica approvata: materiali, attrezzature, parametri, campionamento, istruzioni. *Dove:* Capitolo 15.

**Electronic Batch Record.** Un registro continuo, firmato digitalmente, di ogni evento nella vita del lotto. *Dove:* Capitolo 15.

**Non-conformità e blocco automatico.** Bloccare un lotto nel momento in cui un parametro esce dal suo range validato. *Dove:* Capitolo 15.

**Tracciabilità di lotti e componenti critici.** Collegare lotti di materia prima, parametri di processo e caratteristiche del prodotto finito. *Dove:* Capitolo 15.


**Capacità fissa e colli di bottiglia dello stabilimento.** Pianificare i lotti entro la reale disponibilità di reattori e linee. *Dove:* Capitolo 15.

**LIMS e integrazione di laboratorio.** Portare i risultati analitici nel registro del lotto, in modo tracciabile. *Dove:* Capitolo 15.


### C. Produzione basata su progetti e engineer-to-order

**Un ordine, una distinta base.** Una distinta materiali specifica per l'ordine, revisionata man mano che il progetto evolve. *Dove:* Capitolo 16.

**Ciclo di vita del progetto per fase, sottosmontaggio e operazione.** Tracciare l'avanzamento per ingegneria, fabbricazione, assemblaggio e test. *Dove:* Capitolo 16.

**Gestione delle modifiche ingegneristiche in tempo reale.** Rendere operativa una modifica di progetto immediatamente, con tracciabilità da documento a pezzo. *Dove:* Capitolo 16.

**Pianificazione a capacità finita e conflitti di progetto.** Allocare risorse scarse per priorità, scadenza, dipendenza e rischio. *Dove:* Capitolo 16.


**Controllo dei costi di progetto in tempo reale.** Attribuire materiali, manodopera, subappalto ed energia al progetto, e vedere la deriva in anticipo. *Dove:* Capitolo 16.

**Documentazione tecnica come unica fonte di verità.** Disegni, specifiche e procedure di test collegati all'unità in costruzione. *Dove:* Capitolo 16.

**Gestione della Critical Chain.** Proteggere le date critiche sotto incertezza strutturale piuttosto che ottimizzare il ritmo di linea. *Dove:* Capitolo 16.

**Serializzazione nativa dell'unità.** Ogni macchina o impianto è un'entità serializzata con una storia completa. *Dove:* Capitolo 16.


### D. Produzione in officina meccanica e alta varietà, basso volume

**Variabilità per commessa e per risorsa.** Performance distinta per commessa, per macchina e per la combinazione. *Dove:* Capitolo 17.

**Routing dettagliato e setup frequenti.** Sequenze complesse, operazioni esterne, setup strutturati e cambi utensile. *Dove:* Capitolo 17.

**Schedulazione a capacità finita sotto frammentazione.** Allocare diverse commesse a risorse condivise sotto vincoli di precedenza, attrezzatura e setup. *Dove:* Capitolo 17.

**Tracciabilità di commessa e numero di serie.** Ricostruire la storia di ogni pezzo o commessa, incluse le operazioni esternalizzate. *Dove:* Capitolo 17.


**Documentazione per codice.** Consegnare il disegno corretto, il programma NC e l'istruzione a ogni operazione. *Dove:* Capitolo 17.

**Visibilità sul WIP frammentato.** Vedere dove si trova ogni commessa in un flusso che non è una linea. *Dove:* Capitolo 17.


### E. Produzione assemble-to-order e configurata

**Configurazione tradotta in istruzioni di lavoro.** Trasformare le opzioni a livello ERP in istruzioni, setup e sequenze specifiche per variante. *Dove:* Capitolo 18.

**Componenti serializzati e genealogia a livello di componente.** Tracciare il componente critico, non solo il lotto, per conformità e richiami. *Dove:* Capitolo 18.

**Modifiche ingegneristiche frequenti e cicli di vita brevi.** Assorbire rapidamente nuove revisioni e accorciare l'introduzione di nuovi prodotti. *Dove:* Capitolo 18.

**Bilanciamento di linea a modello misto.** Eseguire diverse varianti in sequenza senza perdere il ritmo. *Dove:* Capitolo 18.


**Controllo qualità a livello di variante.** Applicare le tolleranze e le regole di accettazione che appartengono a quella configurazione. *Dove:* Capitolo 18.


### F. Il MES come un abito su misura

**Nessun MES universale.** Le stesse funzionalità hanno peso diverso in forme di produzione diverse. *Dove:* Capitolo 8.

**Selezione per forma di produzione.** L'alto volume vuole stabilità, takt e SPC in linea; il lavoro per progetto vuole distinta base per ordine, costi e controllo delle modifiche. *Dove:* Capitoli 14 a 18.

**Un portafoglio, non un elenco di controllo.** Scegliere e ponderare le funzionalità invece di acquistare l'intero catalogo. *Dove:* Capitoli 8 e 29.


## Cosa mostra la mappa

Leggendo la terza colonna appare uno schema. Le funzionalità non sono distribuite uniformemente. Un piccolo numero di capitoli --- 8, 9, 10, 13, 25 e 27 --- regge l'architettura, perché l'architettura è dove le funzionalità vengono rese possibili. Le dieci fabbriche reggono il resto, perché una funzionalità è reale solo quando uno stabilimento la usa in una brutta notte.

La mappa mostra anche ciò che l'elenco non può mostrare: nessuna di queste funzionalità, da sola, decide nulla. Un programma è una proposta. Una traccia è un ricordo. Un OEE è un punteggio. La decisione è l'atto che li trasforma in produzione, e l'atto è ciò di cui questo libro ha parlato.

Le due voci architetturali che la prima edizione aveva lasciato implicite sono ora trattate in sezioni proprie: *Agent studio e orchestrazione multi-agente* in **Un Agente o Diversi** (Capitolo 10), e *Composabilità e microservices* in **Le Parti Che Possono Essere Sostituite** (Capitolo 13). L'indice punta lì perché la distinzione tra un agente e diversi, e tra un plugin e un servizio, è architetturale, non estetica.
