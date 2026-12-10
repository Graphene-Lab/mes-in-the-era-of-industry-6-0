# Capitolo 5 --- La Sesta Rivoluzione È un Verbo

Domenica pomeriggio in uno stabilimento che anodizza profili di alluminio è l'ora più tranquilla della settimana. La pressa di estrusione è fredda, le gru sono parcheggiate, e gli unici suoni sono il ronzio della sala dei raddrizzatori e il sospiro periodico di un essiccatore ad aria compressa. Lo stabilimento è fuori Lecco, alla fine di una strada che costeggia un ruscello, e in una domenica di ottobre 2024 non c'è nessuno nell'edificio.

Alle 14:20 il refrigeratore che serve la linea di anodizzazione scatta per un guasto di alta pressione. Il serbatoio che dovrebbe essere a diciannove gradi inizia a salire. Il controllore sulla linea se ne accorge, perché è questo che fanno i controllori, e scrive l'allarme nel proprio registro, e accende una lampada rossa sopra un serbatoio accanto al quale nessuno si trova. Anche il sistema SCADA se ne accorge, e scrive l'allarme nel proprio archivio, e incrementa un contatore su uno schermo in una sala di controllo vuota.

Il servizio di monitoraggio che l'azienda ha acquistato due anni prima se ne accorge anche lui, perché è stato configurato per monitorare quel controllore, e fa la cosa per cui è stato configurato: invia un'e-mail. L'e-mail va a un indirizzo creato durante il progetto, `impianto.alert@` seguito dal dominio dell'azienda, che inoltra al sistema di ticketing dell'integratore e alla casella di posta del proprietario. Il ticket dell'integratore viene aperto automaticamente e assegnato a una coda che viene letta lunedì. La casella di posta del proprietario riceve il messaggio alle 14:21 di domenica, e lui non lo vede, perché è domenica, e perché il messaggio ha un oggetto in inglese che inizia con la parola *warning*, e perché ne riceve circa quaranta a settimana.

Alle 6:20 di lunedì il proprietario, Enrico Bassi, entra nello stabilimento, sente l'odore del serbatoio prima di vederlo, e capisce. Il bagno è a ventisei gradi e lo è da ore. La linea non può partire finché non è tornata a temperatura, il che richiede quattro ore, e il lotto che era nel serbatoio venerdì deve essere decapato e rifatto. Il primo metro vendibile esce dalla linea alle 21:20 di lunedì. Dal guasto al riavvio passano trentuno ore, di cui circa quattro necessarie e ventisette sono state il tempo impiegato da un messaggio per viaggiare da una macchina a un uomo che non c'era.

Il sistema lo sapeva. Ogni sua parte lo sapeva. Il controllore lo sapeva, il SCADA lo sapeva, il servizio di monitoraggio lo sapeva, e l'e-mail lo sapeva. Ciò che nessuno di loro poteva fare era chiudere la valvola, chiamare il numero di manutenzione o svegliare una persona. Erano, nel senso più letterale, verbi senza soggetto.

## Quattro Verbi

Il vocabolario di ciò che mancava non è stato inventato dall'industria del software. È stato inventato da un pilota di caccia.

John Boyd volò nella guerra di Corea e trascorse il resto della sua carriera a riflettere sul perché alcuni piloti vincono un combattimento e altri lo perdono, e la sua risposta, che ha illustrato per decenni in una presentazione chiamata *Patterns of Conflict*, era che il vincitore non è colui che ha l'aereo più veloce, ma colui che completa un ciclo più velocemente: osserva, orienta, decide, agisce, e poi osserva di nuovo, con la nuova osservazione plasmata dall'azione appena compiuta.

Ho sentito spiegare il ciclo una volta da un colonnello dell'aeronautica in pensione, in una sala conferenze di un hotel a Roma, di fronte a un pubblico di responsabili della produzione venuti per un altro intervento. Lo disegnò su un foglio a fogli mobili in circa novanta secondi, e poi disse la cosa che fece calare il silenzio nella sala. Il ciclo non sono quattro passaggi, disse. È un passaggio che avviene quattro volte, e se uno qualsiasi dei quattro è lento, l'intera cosa è lenta, e il nemico è dentro il tuo ciclo prima che tu abbia finito di orientarti.

![Diagramma](../../assets/diagrams/d05-agent-loop.IT.svg)

Guarda il diagramma. Osserva lo stabilimento. Comprendi l'azienda. Decidi. Agisci attraverso uno strumento. Registra la decisione. E poi osserva di nuovo, con il registro come parte di ciò che osservi. La forma è quella di Boyd, e la differenza rispetto alla dashboard è la freccia che esce dalla casella contrassegnata *agisci* e torna sullo stabilimento. Nell'apparato dell'Industria 4.0, quella freccia non esisteva. Il ciclo andava dal sensore allo schermo alla persona, e poi si fermava, e la persona avviava un ciclo diverso in una stanza diversa con un diverso set di strumenti, di solito un telefono e una riunione.

I quattro verbi sono parole ordinarie, e l'ordinarietà è deliberata. La rivoluzione, se questa è la parola, non è nei nomi. È nel fatto che un sistema può ora eseguire i verbi sullo stabilimento reale, alla velocità con cui lo stabilimento produce eventi, e lasciare traccia di averlo fatto.

## La Lunga Discendenza

Sarebbe disonesto presentare questo come qualcosa apparso dal nulla nel 2024. L'ambizione è vecchia, e ha fallito due volte prima, e i fallimenti sono istruttivi.

Negli anni Settanta un gruppo di Stanford costruì un programma chiamato MYCIN che poteva diagnosticare infezioni del sangue e raccomandare antibiotici. Funzionava, nel senso che le sue raccomandazioni furono giudicate buone quanto o migliori di quelle dei medici che lo testarono, e non fu mai usato in un ospedale, perché richiedeva troppo tempo per essere consultato, perché i medici non si fidavano di una macchina che non poteva spiegarsi nei loro termini, e perché le questioni legali ed etiche non avevano risposte. La conoscenza in MYCIN era scritta a mano: diverse centinaia di regole, ciascuna digitata da una persona che aveva intervistato un esperto.

Nel 1980 un gruppo della Carnegie Mellon costruì un programma chiamato XCON, poi R1, che configurava gli ordini per i computer della Digital Equipment Corporation. Questo entrò in produzione, e fu un vero successo commerciale per un po', facendo risparmiare all'azienda, si dice, decine di milioni di dollari all'anno ottenendo configurazioni corrette al primo tentativo. E poi divenne un onere di manutenzione, perché ogni nuova linea di prodotto richiedeva nuove regole, e le regole interagivano, e le persone che capivano le interazioni andarono in pensione.

Entrambi i sistemi erano fragili allo stesso modo. La loro conoscenza era un insieme di regole scritte a mano, e un sistema basato su regole è buono solo quanto l'immaginazione di chi ha scritto le regole. Il mondo ha più casi di quanti lo scrittore di regole ne abbia pensati, e ogni caso al di fuori delle regole è un fallimento senza degradazione elegante.

Poi arrivò la svolta statistica, e il paper sui transformer del 2017, e nel novembre 2022 un'interfaccia di chat che rese l'intera cosa visibile a persone che non leggono paper. Ciò che i modelli di quella generazione potevano fare era comprendere il linguaggio e produrlo. Ciò che non potevano fare, all'inizio, era nient'altro. Nel 2023 le interfacce dei modelli impararono a chiamare funzioni: a emettere una richiesta strutturata per un'azione, far eseguire l'azione al chiamante e ricevere il risultato. Entro il 2024 un modello poteva ricevere un set di strumenti e un obiettivo, e poteva scegliere tra gli strumenti, in sequenza, adattandosi man mano che arrivavano i risultati. Nel novembre 2024 apparve il Model Context Protocol come modo comune per descrivere e governare quegli strumenti, così che un modello potesse raggiungere un sistema senza che il sistema dovesse essere ricostruito per esso.

La discendenza conta perché ti dice cosa è cambiato. La conoscenza di MYCIN erano regole. La conoscenza di XCON era regole. La conoscenza del modello è una rappresentazione statistica compressa di un'enorme quantità di testo, che è una cosa diversa e strana, ed è molto bravo con il linguaggio e molto cattivo nell'aritmetica per cui non gli è stato dato uno strumento. Ciò che gli ultimi due anni hanno aggiunto non è intelligenza. Sono mani.

## Cos'è AgentBridge

AgentBridge è il nome che ho dato alla cosa che sto costruendo, e voglio descriverla con precisione, perché la precisione è l'argomento.

È un processo host con un nucleo al suo interno. L'host possiede la conversazione, il programma di lavoro, la memoria e le connessioni con il mondo esterno: uno stack SIP per effettuare e ricevere telefonate su linee telefoniche ordinarie, un bot Telegram così che una persona possa parlare con esso da un telefono senza installare nulla, e un endpoint HTTP che parla l'API compatibile con OpenAI così che qualsiasi client in grado di parlare con un modello possa parlare con esso. Il nucleo è il ciclo: prende un obiettivo, guarda lo stato del mondo, decide cosa fare dopo, lo fa, e guarda di nuovo.

Le mani sono i plugin. Un plugin è un assembly .NET, compilato, che si trova in una cartella chiamata `Tools/`. Eredita da una classe base, espone metodi, e quei metodi sono gli strumenti. L'interfaccia non è scritta a mano in un file di schema e poi implementata separatamente; è derivata dal codice stesso. L'agente legge la firma, i nomi e i tipi dei parametri, e la documentazione allegata al metodo, ed è ciò che vede quando decide cosa può fare. Questo sembra un dettaglio di ingegneria del software. È il dettaglio che fa funzionare il resto, perché significa che la descrizione dello strumento e il comportamento dello strumento non possono divergere. C'è una sola fonte di verità, ed è il codice compilato.

Quando l'agente chiama uno strumento, la chiamata è un'invocazione di metodo all'interno dello stesso processo. Non c'è richiesta HTTP, nessuna coda di messaggi, nessuna serializzazione degli argomenti in un payload e ritorno, nessun salto di protocollo tra la decisione e l'azione. Il metodo viene eseguito nell'host, nello stesso spazio di memoria, in microsecondi. Un plugin lasciato cadere nella cartella viene scoperto e attivo in circa trenta secondi, senza un riavvio e senza una ridistribuzione. Ogni chiamata passa attraverso una sandbox che opera a livello applicativo: prima che il corpo del metodo venga eseguito, gli argomenti vengono controllati, i permessi vengono controllati, i percorsi dei file vengono confinati, le quote vengono applicate. La sandbox non è un contenitore e non è una macchina virtuale. È un confine disegnato nel codice attorno a ciò che uno strumento è autorizzato a toccare, che è il posto giusto per esso, perché la cosa che ha bisogno di essere confinata non è il processo ma l'intenzione.

La memoria è deterministica. Ciò che l'agente ha fatto, quando, con quali argomenti, e cosa è tornato indietro è scritto in un archivio che può essere letto e riprodotto, non tenuto in una finestra di contesto che cambia forma man mano che la conversazione cresce. Questo conta più di quanto sembri. Un sistema che ricorda tenendo il passato recente in un buffer è un sistema la cui memoria è una funzione di quanto è successo da allora. Un sistema che ricorda scrivendo ciò che ha fatto è un sistema che puoi controllare martedì per qualcosa che è successo domenica.

E l'intera cosa funziona dove sono i dati: su un server nella rete dello stabilimento stesso, o nella nuvola privata dell'azienda, che è l'argomento di un capitolo successivo.

Ci sono tre cose che non è, e ciascuna di esse conta più dell'elenco delle cose che è. Non è un agente di programmazione. Questa è la prima cosa che la gente assume, perché gli agenti più visibili degli ultimi due anni scrivono software, e perché un sistema che può chiamare strumenti sembra un sistema che può scriverli. AgentBridge non scrive software sul pavimento dello stabilimento e non modifica i propri plugin. I plugin sono compilati dagli ingegneri, revisionati e versionati, e l'agente sceglie tra di loro. La distinzione conta per la stessa ragione per cui un chirurgo non forgia il bisturi.

Non è un chatbot con una cartella di plugin. Un chatbot risponde; questa cosa agisce, e poi guarda cosa è successo. La differenza non è la qualità del linguaggio. È che il ciclo si chiude, e che la chiusura è registrata.

Non è un servizio cloud, e la ragione non è ideologica. I dati di una fabbrica sono pesanti, privati e spesso regolamentati, e le decisioni devono avvenire in millisecondi, e nessuna di queste condizioni è soddisfatta inviando la telemetria dello stabilimento a un data center e aspettando una risposta. L'agente vive dentro le mura, e si estende solo per le cose che vivono fuori da esse, come l'e-mail di un cliente o un modello linguistico migliore di quello sulla macchina locale.

Il Model Context Protocol è supportato, e vale la pena essere precisi su cosa per. MCP è un modo per descrivere strumenti e i loro permessi a un modello, e AgentBridge lo usa per raggiungere sistemi che non possiede: un servizio di terze parti, l'API di un partner, uno strumento che qualcun altro mantiene. È interoperabilità, al bordo. Non è il meccanismo interno, perché il meccanismo interno è una chiamata di metodo, e una chiamata di metodo non ha bisogno di un protocollo.

## Tre Differenze

Allora cosa rende questo diverso dall'Industria 4.0 con un chatbot attaccato? Tre cose, e non sono tecniche.

La prima è l'autorità decisionale all'interno di un'enveloppe dichiarata. All'agente non viene chiesto di essere saggio. Gli viene detto, in un documento che un direttore di stabilimento firma, cosa può decidere da solo, cosa può decidere e riferire, cosa richiede una seconda chiave, e cosa è proibito. Dentro quell'enveloppe agisce senza chiedere. Fuori, si ferma e chiede. L'enveloppe è l'innovazione, e non è una funzionalità software; è una decisione aziendale che il software è costruito per rispettare.

La seconda è l'azione sul mondo reale attraverso strumenti. Non una raccomandazione in una finestra di chat, ma un punto di regolamento cambiato, un ordine di lavoro riorganizzato, una richiesta di acquisto creata, una telefonata effettuata a un fornitore, un documento generato e inviato. L'azione è la prova. Un sistema che può solo consigliare è un sistema il cui consiglio può essere ignorato, e un consiglio che può essere ignorato è un consiglio che sarà ignorato nel momento esatto in cui conta, che è il momento in cui la persona è occupata.

La terza è la responsabilità: un registro, una ragione e un nome. Ogni azione che l'agente compie viene scritta con l'osservazione che l'ha scatenata, le alternative che ha considerato, l'enveloppe che ha consultato e lo strumento che ha chiamato. Una persona può leggere il registro martedì e dissentire da domenica. E c'è un nome attaccato, che è il nome dell'azienda che lo gestisce, perché l'agente non è una persona giuridica e non può essere citato in giudizio, e fingere il contrario è come un progetto serio diventa uno scandalo.

Metti insieme queste tre cose e hai qualcosa che l'Industria 4.0 non aveva, che è un sistema che può essere ritenuto responsabile per un risultato. Questo è ciò che la parola *agente* significa nel linguaggio ordinario, prima che l'industria del software la prendesse in prestito. Un agente è qualcuno che agisce per tuo conto e risponde di ciò che ha fatto.

## L'Obiezione dell'Esperto Fragile

L'obiezione è quella ovvia, e arriva in due metà.

La prima metà dice: siamo già stati qui. I sistemi esperti promettevano di catturare il giudizio del miglior ingegnere e fallirono perché il mondo era più grande delle regole. Un modello linguistico è un'approssimazione statistica del testo, e il testo non è lo stabilimento. Sarà confidentemente sbagliato in modi più difficili da rilevare di una regola mancante, e lo farà alla velocità di una macchina.

La seconda metà dice: un modello che allucina non ha posto vicino a un forno.

Entrambe le metà hanno ragione sul rischio, e l'architettura è la risposta, quindi lasciatemela dare nell'ordine in cui accade.

L'agente non legge una temperatura dalla sua memoria di quali sono di solito le temperature. Chiama uno strumento, lo strumento legge il sensore, e il numero che torna è il numero che il sensore ha prodotto. Il compito del modello è decidere *quale* strumento chiamare e *cosa* fare con il risultato; il numero stesso non è mai generato dal modello. Questa è la singola decisione di progettazione più importante del sistema, ed è la ragione per cui la parola *allucinazione* non si applica alla misurazione. Un modello può sbagliare su quale strumento chiamare, e il registro lo mostrerà, e l'enveloppe limiterà il danno. Non può sbagliare sulla temperatura, perché non ha prodotto la temperatura.

La fragilità di MYCIN e XCON veniva dallo stesso posto: la loro conoscenza era scritta a mano, in regole, da persone che dovevano immaginare ogni caso in anticipo. La conoscenza in una fabbrica gestita da agenti non è scritta in regole. È nel codice dell'azienda, nei suoi dati, nelle sue procedure, esposti come strumenti con firme. Quando lo stabilimento cambia, il codice cambia e gli strumenti cambiano con esso, e non c'è una base di conoscenza separata da mantenere e nessuno scrittore di regole da tenere in busta paga. Questo non rende il sistema corretto. Lo rende manutenibile, che è la differenza tra un sistema che fallisce una volta e un sistema che fallisce per sempre.

E l'ultima parte della risposta è l'enveloppe, che è l'argomento del prossimo capitolo. Un modello con autorità illimitata è pericoloso. Un modello con un'enveloppe, una sandbox, un registro e una persona che può revocarlo è un collega con un periodo di prova. La domanda non è se l'agente può sbagliare. Certo che può. La domanda è se, quando sbaglia, lo stabilimento lo scopre in secondi e il registro mostra perché.

## L'Inaspettato È il Prodotto

C'è un'abitudine mentale nella produzione che tratta la fabbrica come un processo che funziona. Il processo è progettato, la linea è bilanciata, il programma è emesso, e il compito della gestione è mantenere il processo dentro il suo design. Da quel punto di vista, l'inaspettato è un difetto: una deviazione, un incidente, una perdita.

Sono arrivato a pensare che sia l'opposto. Una fabbrica non è un processo che funziona. È un processo che viene interrotto, e le interruzioni sono dove si guadagna o si perde denaro. Il forno che deriva. Il fornitore che è in ritardo. Il cliente che chiama alle 6:52 e vuole sapere di venerdì. L'utensile che si rompe alle 2:15 del mattino. Nessuno di questi è nel design. Tutti sono il lavoro effettivo.

Un sistema che esegue solo è cieco al proprio prodotto, perché il suo prodotto è la gestione dell'interruzione, e la gestione non è nel piano. Questo è il motivo per cui il MES degli ultimi trent'anni, costruito per eseguire e registrare, ha così poco da dire sui momenti che determinano il mese. Può dirti che l'ordine era in ritardo. Non può dirti cosa ha fatto al riguardo, perché non ha fatto nulla.

Il prodotto dell'agente sono precisamente quei momenti. È costruito per notare la deriva, per sapere quanto sono costate le ultime tre derive, per agire dentro il suo enveloppe, e per scrivere ciò che ha fatto. Le trentuno ore a Lecco sono il suo soggetto naturale: non il serbatoio, che era a posto, e non il refrigeratore, che era a posto finché non lo è stato, ma le ventisette ore in cui uno stabilimento sapeva qualcosa e non ha fatto nulla.

La parola per questo non è intelligenza. È agenzia, ed è un verbo, motivo per cui la sesta rivoluzione non è una macchina che puoi fotografare. Puoi fotografare il robot. Non puoi fotografare la decisione, tranne che nel registro dove è stata scritta, che è una fotografia povera e un ottimo documento.

"Decidi" è una parola facile da dire. È la parola che tutti in questo settore usano quando vogliono sembrare moderni, e copre tutto, da un termostato a un consiglio di amministrazione. Il prossimo capitolo la rende precisa, perché un sistema che decide senza un confine non è un agente. È un pericolo con un buon vocabolario.
