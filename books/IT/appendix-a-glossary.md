# Appendice A --- Un Glossario della Nuova Lingua

Il vocabolario del software manifatturiero è vecchio, preso in prestito e mal tradotto. Questo glossario definisce i termini come questo libro li usa, in linguaggio semplice, con il capitolo in cui il termine opera.

**Agent.** Un sistema software a cui viene assegnato un obiettivo, lo decompone in passaggi, sceglie strumenti, agisce, osserva il risultato e aggiusta il piano. In questo libro, un agent non è un chatbot con un prompt più lungo. È un sistema con autorità all'interno di un'envelope, una memoria e un log.

**AgentBridge.** L'host e i plugin che fanno funzionare un agent all'interno di un'azienda. Gira sull'hardware dell'azienda, parla l'API OpenAI ai clienti, espone MCP per l'interoperabilità, risponde al telefono tramite SIP e fornisce all'agent librerie compilate come strumenti. È il soggetto dei Capitoli 5, 7, 8 e 11.

**API gateway.** La singola porta attraverso cui un cliente raggiunge i servizi di un sistema. È dove identità, limiti di velocità e audit possono essere applicati una volta, invece che in ogni servizio. Capitolo 13.

**As-built record.** Il registro di ciò che è stato effettivamente realizzato: materiali, parametri, macchine, persone, tempi, risultati. È ciò che un revisore chiede dopo il fatto. Il MES esiste per produrlo; l'argomento di questo libro è che produrlo non basta.

**ATO (assemble-to-order).** Una forma di produzione in cui il prodotto è costruito da moduli standard dopo che l'ordine del cliente fissa la configurazione. Capitolo 18.

**B2MML.** Business To Manufacturing Markup Language, l'implementazione XML del vocabolario ISA-95. È come un ERP e un MES possono scambiarsi ordini, programmi e report senza inventare un dialetto privato.

**Batch record (EBR and MBR).** Il Master Batch Record è la ricetta approvata e le sue istruzioni; l'Electronic Batch Record è il registro firmato e continuo di un'esecuzione di essa. Capitolo 15.

**BOM (bill of materials).** L'elenco delle parti che compongono un prodotto, disposte a livelli. Letto verso l'alto descrive il prodotto; letto verso il basso dice cosa acquistare e produrre. Nel lavoro engineer-to-order appartiene all'ordine, non al catalogo. Capitoli 2 e 16.

**Changeover.** Il lavoro di spostare una linea o una macchina da un prodotto, formato o codice a un altro. Nella produzione ad alto volume è una delle più grandi perdite controllabili. Capitolo 14.

**Critical Chain.** Un metodo di pianificazione che protegge le date che contano concentrando il buffer sulla catena di compiti dipendenti, piuttosto che su ogni compito. Capitolo 16.

**Decision envelope.** Il confine scritto di ciò che un agent può decidere senza chiedere: denaro, tempo, sicurezza, promessa al cliente. È un documento aziendale, non un'impostazione software. Capitoli 6 e 27.

**Decision latency.** Il tempo tra il momento in cui un fatto diventa conoscibile e il momento in cui una decisione viene presa. È la quantità che questo libro pone al centro dell'economia. Capitolo 28.

**Digital twin.** Un modello vivente dell'impianto, alimentato dall'impianto, usato per provare una decisione prima di pagarla. Non un'immagine 3D. Capitolo 24.

**Dispatch.** Inviare il prossimo lavoro a una stazione, un operatore o un centro di lavoro, nell'ordine che il piano intende. Capitolo 10.

**ECN (engineering change notice).** L'atto formale di modificare un progetto, con i documenti, le parti e le unità già in produzione tutti allineati. Capitolo 16.

**Edge computing.** Elaborazione presso o vicino alla macchina, così che una decisione possa essere presa in millisecondi e sopravvivere a un collegamento interrotto con il cloud. Capitoli 7 e 9.

**ETO (engineer-to-order).** Una forma di produzione in cui ogni ordine è un progetto con il proprio design, BOM, routing e storia. Capitolo 16.

**Genealogy.** La relazione genitore-figlio tra materiali, componenti e prodotti finiti: quale lotto è finito in quale lotto, quale componente in quale unità. Capitoli 15, 18 e 19.

**Golden batch.** Il lotto le cui condizioni hanno prodotto il miglior risultato, catturato così che le condizioni possano essere riconosciute e riprodotte. Capitolo 24.

**Historian.** Il database che conserva dati di processo con timestamp per anni, alla frequenza con cui l'impianto li produce. È una memoria, non un giudizio. Capitoli 1 e 9.

**IEC 62443.** La famiglia di standard per la sicurezza dell'automazione industriale e dei sistemi di controllo. È il riferimento per segmentazione, zone, condotti e hardening. Capitolo 7.

**ISA-88 / IEC 61512.** Lo standard per il controllo batch: ricette, procedure, unità e il modello che separa il prodotto dall'impianto che lo produce. È la grammatica dietro il Master Batch Record. Capitolo 15.

**ISA-95 / IEC 62264.** Lo standard che organizza la fabbrica in livelli, dal processo al livello zero all'ERP al livello quattro, con le operazioni manifatturiere al livello tre. Pubblicato nel 2000. Capitoli 1 e 2.

**JWT.** JSON Web Token, un token firmato che trasporta identità e permessi. È come un agent può agire come utente di un ERP senza ricevere il database. Capitolo 13.

**Kill switch.** Il controllo che ferma immediatamente l'autorità di un agent, senza negoziare e senza attendere uno shutdown elegante. È l'ultimo dei cinque controlli del Capitolo 27, e quello che deve essere testato prima di essere necessario.

**Knowledge graph.** Una memoria di entità e relazioni --- ordine, materiale, macchina, persona, difetto, documento --- che permette a una domanda di camminare da un sintomo a una causa. Capitolo 25.

**Little's Law.** La relazione tra lavoro in corso, produttività e tempo di ciclo: WIP equivale a produttività per tempo di ciclo. Trasforma un'abitudine produttiva in una promessa aritmetica. Capitoli 10 e 28.

**MCP (Model Context Protocol).** Un modo standard per un modello di raggiungere strumenti e dati al di fuori di sé. In AgentBridge è un canale di interoperabilità, non l'architettura interna, e in questo libro è anche un confine di governance: definisce ciò che l'agent può toccare. Capitoli 5 e 27.

**MES (manufacturing execution system).** Software che traccia e documenta la trasformazione di materie prime in prodotti finiti, al livello tre di ISA-95. L'acronimo è stato coniato nei primi anni '90. Capitoli 1 e 2.

**MES-Tool.** Il plugin per azienda che dà all'agent mani nei formati di dati, protocolli e documenti propri di quell'azienda. Viene costruito dopo uno studio dell'azienda, non prima. Capitolo 8.

**MOM (manufacturing operations management).** Il nome collettivo per i sistemi al livello tre di ISA-95: MES, sistemi di laboratorio, sistemi di magazzino, sistemi di manutenzione. È ciò che lo standard chiama il livello prima che diventi un prodotto. Capitolo 1.

**mTLS (mutual TLS).** Una connessione in cui entrambi i lati presentano un certificato, così che un servizio sappia non solo che il canale è criptato ma chi si trova all'altra estremità. Capitolo 7.

**OEE (overall equipment effectiveness).** Disponibilità per performance per qualità. Definito da Seiichi Nakajima nel 1982 come parte della total productive maintenance. L'affermazione che l'85 percento sia "world class" è un mito da ritirare. Capitoli 10 e 14.

**OODA loop.** Osserva, orienta, decidi, agisci: la descrizione di John Boyd di come un pilota di caccia, o una fabbrica, trasformi una situazione in cambiamento in azione più velocemente dell'altra parte. Capitolo 5.

**OPC UA.** Lo standard di comunicazione industriale indipendente dalla piattaforma, pubblicato nel 2006 e standardizzato come IEC 62541. È come un impianto espone i suoi dati con un nome e un tipo, non solo un numero. Capitolo 9.

**PLC (programmable logic controller).** Il computer industriale che chiude il ciclo di controllo al livello uno, inventato nel 1969 per sostituire i pannelli di relè. È veloce, deterministico e deliberatamente ristretto. Capitolo 2.

**Plugin.** In AgentBridge, un assembly .NET compilato nella cartella `Tools/` i cui metodi diventano gli strumenti dell'agent. Viene caricato in-process, la sua interfaccia è derivata dal codice, e può essere aggiunto mentre il sistema è in esecuzione. Capitolo 8.

**RAG (retrieval-augmented generation).** Un pattern in cui a un modello viene fornita una selezione di documenti prima che risponda. È utile, e non è la stessa cosa di una memoria deterministica: la selezione è una seconda inferenza, e costa token e tempo. Capitolo 5.

**RAMI 4.0.** L'architettura di riferimento tedesca per Industrie 4.0, pubblicata come DIN SPEC 91345 nel 2016. Dà allo stack un vocabolario, non una decisione. Capitolo 3.

**Red teaming.** Attaccare deliberatamente un sistema, o le sue regole, per trovare il caso in cui fallisce prima che lo faccia un cliente. Capitolo 27.

**SCADA (supervisory control and data acquisition).** Il sistema al livello due che supervisiona un processo e lo presenta a un operatore. È una sala di controllo, non un decisore. Capitolo 1.

**SPC (statistical process control).** L'uso di grafici di controllo, introdotti da Walter Shewhart nel 1924, per distinguere un processo che varia da un processo che è cambiato. Capitolo 14.

**Takt time.** Il ritmo imposto dalla domanda: tempo di produzione disponibile diviso per la quantità che il cliente richiede. La parola tedesca per il battito di un metronomo. Capitolo 14.

**Tool.** In questo libro, l'unità di capacità che viene data a un agent: un metodo, una libreria, un permesso. Uno strumento non è uno script e non è un endpoint; è una funzione che l'agent può chiamare e il cui risultato può vedere. Capitoli 5 e 8.

**UNS (unified namespace).** Un unico livello coerente di denominazione e dati tra OT e IT, così che ogni segnale abbia un percorso e un significato unici. Capitolo 9.

**WIP (work in progress).** Il materiale che è entrato in produzione e non è ancora diventato prodotto finito. La sua quantità è una promessa sul tempo. Capitoli 10 e 17.

**21 CFR Part 11.** La regolamentazione degli Stati Uniti, emessa nel 1997, per i record elettronici e le firme elettroniche nella produzione regolamentata. È il motivo per cui un electronic batch record ha una audit trail e una firma. Capitolo 15.
