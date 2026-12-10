# Capitolo 8 --- Lo strumento è il mestiere

Un lunedì di aprile passo la mattina alla Vetreria Bosco, in piedi in fondo alla linea due con un quaderno, e il giovedì passo la mattina in un'officina fuori Reggio Emilia dove un'azienda costruisce una macchina riempitrice speciale ogni trimestre, tre milioni di euro l'una. Venerdì ho due pagine di appunti che, a prima vista, sembrano scritte su due pianeti diversi.

Alla vetreria i numeri arrivano a fiume. Duemila bicchieri all'ora, tre turni, quarantottomila al giorno. Trecento tag sullo storico, la maggior parte campionati una volta al secondo. Il forno riporta le sue cinque zone ogni secondo, le formatrici riportano il peso di una goccia a ogni ciclo, il lehr riporta una temperatura ogni dieci secondi, e la stazione di ispezione scarta un bicchiere e scrive un codice motivo circa undici volte al minuto. Il collo di bottiglia si sposta. Chiara Ferrero percorre la linea con me e dice: "Alle nove era il lehr. Adesso è la stazione tre. Alle undici sarà il fine linea, perché il pallettizzatore è vecchio." Ogni venti minuti il vincolo è da un'altra parte, e ogni venti minuti qualcuno deve accorgersene.

Dal costruttore di macchine i numeri arrivano a filo. Una macchina, quattromila righe di distinta base, un quarto d'anno, una catena critica che passa per un fornitore idraulico di Parma. Il dato non è un segnale. È una data, una revisione, un ordine di acquisto, la fotografia di un collettore con una perdita, e un'email di un cliente che chiede se l'undicesima settimana è ancora l'undicesima settimana. Il collo di bottiglia non si sposta ogni venti minuti. Si sposta quando chiama un fornitore.

Ho fatto le stesse quattro domande in tutti e due i posti, e ho ricevuto risposte opposte a tutte e quattro. Qual è il ciclo di una decisione? Alla vetreria, da secondi a minuti. Dal costruttore, da giorni a settimane. Quanto è denso il dato? Alla vetreria, centomila numeri all'ora. Dal costruttore, qualche centinaio di documenti per progetto e quasi nessuna telemetria. Chi decide? Alla vetreria, il capoturno e il tecnico del forno. Dal costruttore, il project manager e il cliente. Quanto costa una decisione in ritardo? Alla vetreria, qualche centinaio di bicchieri e un cliente che telefona. Dal costruttore, una settimana di penali su un contratto da milioni.

Stesse domande. Risposte opposte. Due aziende, centocinquanta chilometri di distanza, entrambe fanno cose con le mani, e nessun software al mondo potrebbe essere configurato per servirle entrambe senza diventare un prodotto diverso in ciascuna.

## Due tipi di secondo

La prima cosa che uno studio deve stabilire è l'unità di tempo in cui la fabbrica vive davvero, perché tutto il resto ne discende.

Alla Vetreria Bosco l'unità è il secondo. Un bicchiere esce dalla macchina IS ogni 1,8 secondi, e se una stazione resta indietro di un decimo di secondo l'intera linea perde il ritmo, e una linea che ha perso il ritmo produce bicchieri con uno spessore di parete che va alla deriva. Le decisioni della fabbrica riguardano quindi intervalli molto brevi: se rallentare l'estrazione, se tenere nove minuti, se spostare un cambio formato dalle due del pomeriggio alle undici e mezza. Un sistema che risponde a queste domande in quindici minuti non è lento. È irrilevante.

Dal costruttore di macchine l'unità è la settimana. Un gruppo idraulico che arriva con tre settimane di ritardo non richiede una decisione nel secondo successivo; richiede una decisione nei due giorni successivi, e la decisione è una trattativa con un cliente, una ri-sequenziazione di un reparto montaggio e una telefonata a un secondo fornitore. Un sistema che risponde in quindici minuti non è veloce. È prematuro, perché la risposta deve essere concordata con tre persone che non sono nell'edificio.

È per questo che l'espressione "tempo reale" è una delle più fuorvianti del software industriale. Ogni fornitore la promette. Ciò di cui una fabbrica ha bisogno non è la latenza più breve possibile. È la latenza che corrisponde alla decisione, e la disciplina di non rispondere più in fretta di quanto l'organizzazione possa assorbire. Una vetreria che riceve una risposta in nove minuti è ben servita. Un costruttore di macchine che riceve una risposta in nove minuti la ignorerà, perché la risposta non è stata discussa con il cliente, e una risposta ignorata è peggio di nessuna risposta: insegna alle persone che il sistema non capisce il loro lavoro.

Ho scritto le due unità di tempo in cima al quaderno, nella stessa colonna, e ho tracciato una linea tra loro, perché tutto ciò che è venuto dopo dipendeva da quella linea.

## L'inventario delle decisioni

La seconda cosa che uno studio deve stabilire è che cosa la fabbrica decide davvero, che quasi mai è ciò che le sue procedure dicono che decide.

Ho una pagina nel quaderno che ho finito per chiamare inventario delle decisioni. Ha cinque colonne: la decisione, la persona che la prende, quanto tempo impiega, quanto costa quando è tardi, e quali informazioni la persona vorrebbe avere. È una pagina noiosa. È anche l'unica pagina che abbia mai cambiato un progetto.

Alla vetreria l'inventario è uscito a quarantuno decisioni. Nove di esse spiegavano la maggior parte del denaro. La più grande non era il forno. Era la scelta di quale ordine lavorare quando una deriva impone un rallentamento: tre ordini in coda, tutti e tre promessi, e il capoturno deve decidere quale cliente riceve il ritardo. Prende quella decisione circa due volte a settimana, le costa undici minuti, e quando sbaglia il costo è una telefonata di un cliente e a volte una nota di credito. L'informazione che avrebbe voluto avere non era una temperatura. Era la clausola di penale in ciascuno dei tre contratti.

Dal costruttore l'inventario è uscito a ventisei decisioni. La più grande era la data di congelamento: il momento dopo il quale il progetto smette di cambiare, così che l'officina possa costruire. Il responsabile tecnico la prende una volta per macchina, gli costa una settimana di discussione, e quando sbaglia il costo è o una riprogettazione all'ottava settimana o un cliente che voleva una funzione possibile alla terza. L'informazione che avrebbe voluto avere era un elenco di quali modifiche aperte avrebbero davvero toccato il telaio già ordinato.

Nessuna di quelle due decisioni è in un elenco di funzioni di un MES. Entrambe sono il motivo per cui la fabbrica ne comprerebbe uno.

L'inventario è anche un filtro, e questa è la parte che fa risparmiare. Una fabbrica con quarantuno decisioni non ha bisogno di quarantuno automazioni. Ha bisogno delle nove che portano il denaro, e ha bisogno che siano giuste, e le altre trentadue possono restare dove sono, nel quaderno di turno e nella testa delle persone, perché il costo di sbagliarle è piccolo e il costo di automatizzarle no. Ho visto progetti morire di ambizione: un perimetro di duecento decisioni, un budget per venti, e una consegna che non soddisfa nessuno. L'inventario è il modo per trovare le venti.

## Che cos'è uno strumento

C'è un motivo se la parola nel titolo è *strumento* e non *modulo* o *connettore*, e viene dall'officina, non dal software.

La cassetta di un falegname contiene una pialla, uno scalpello, un truschinello, una squadra. Ognuno è una forma che si adatta a una mano e a un compito. Nessuno è generale. Uno scalpello è un cattivo martello e un martello è un cattivo scalpello, e il motivo per cui un falegname li possiede entrambi è che il lavoro è fatto di momenti diversi, e ogni momento ha una forma. Il mestiere non è nel legno e non è nel braccio. È nell'adattamento tra lo strumento e il momento, e un falegname che deve arrangiarsi con uno strumento generale è un falegname più lento di suo nonno.

Lo strumento che descrivo si chiama, in AgentBridge, plugin, e meccanicamente è l'oggetto meno impressionante di questo libro. È un assembly .NET compilato, un file con estensione `.dll`, lasciato cadere in una cartella chiamata `Tools/`. L'host sorveglia la cartella. Quando compare un nuovo assembly, l'host lo carica, legge i suoi metodi pubblici e ne ricava l'interfaccia che l'agente userà: il nome dello strumento, i parametri che accetta, i tipi che restituisce, la descrizione che il modello leggerà quando decide se chiamarlo. Non c'è un file di registrazione, nessuno schema da mantenere, nessun servizio da avviare. Il tempo tra il lancio del file e la capacità dell'agente di chiamarlo è di circa trenta secondi.

È tutto qui il trucco, e vale la pena essere precisi sul perché conta. L'interfaccia è ricavata dal codice, il che significa che il codice è l'unica fonte di verità. Non c'è un secondo documento che possa scadere, nessuno schema YAML che dice che un parametro è una stringa quando il metodo prende un intero, nessun salto di protocollo tra l'agente e la funzione che vuole eseguire. L'agente chiama il metodo nello stesso processo, nella stessa memoria, con gli stessi tipi, e la chiamata impiega microsecondi invece delle decine di millisecondi di un giro di rete. Quando l'ingegnere della fabbrica cambia un parametro, l'agente vede il cambiamento al caricamento successivo, perché non c'è mai stata una copia.

![Diagram](../../assets/diagrams/d08-plugin-anatomy.IT.svg)

Intorno a ogni chiamata c'è una sandbox. Lo strumento dichiara ciò che può toccare --- quale database, quale percorso di file, quale indirizzo di rete --- e l'host fa rispettare la dichiarazione. Uno strumento che prova ad aprire una connessione che non ha dichiarato fallisce, e il fallimento viene registrato con lo stesso timestamp della chiamata. Non è una funzione di sicurezza aggiunta alla fine. È ciò che rende possibile lasciare che l'ingegnere di una fabbrica scriva uno strumento: il raggio d'azione è scritto nella prima pagina del sorgente.

Ho visto la sandbox essere messa alla prova da un uomo che non aveva mai scritto un plugin. Si chiama Elia, ha ventisei anni, è il secondo tecnico di manutenzione della vetreria, e gli era stato dato l'incarico perché era l'unica persona dell'edificio capace di leggere un programma PLC senza imprecare. Si è seduto con un portatile nell'ufficio accanto alla linea due, con il ventilatore acceso perché la finestra non si apre, e ha scritto uno strumento che restituisce l'ultima volta che uno stampo è stato cambiato su una qualsiasi delle quattro formatrici. Gli sono voluti due pomeriggi, la maggior parte dei quali spesi sulla query al database più che sullo strumento.

Lo strumento dichiarava di aver bisogno di accesso in lettura a una tabella e a nient'altro. Quando Elia, provandolo, ha lasciato una riga che apriva un file sulla cartella condivisa della fabbrica, la chiamata è fallita con un messaggio che nominava il file e la dichiarazione, e il fallimento è comparso nel log accanto alle chiamate riuscite. Ha letto il messaggio, ha cancellato la riga e ha di nuovo lasciato cadere l'assembly in `Tools/`. Trenta secondi dopo l'agente poteva rispondere a una domanda che prima richiedeva di camminare fino alla macchina e guardare un foglio plastificato agganciato al carter.

È tutto qui il programma di formazione per un autore di strumenti, ed è più breve del programma di formazione per il terminale MES della porta accanto. È breve perché il fallimento è leggibile. Un sistema che ti dice esattamente cosa ha rifiutato e perché può essere imparato da una persona con un problema specifico e due pomeriggi. Un sistema che fallisce con uno stack trace e un ticket di assistenza no.

Uno strumento, in questo senso, non è un piccolo programma che fa tutto. È una forma per una decisione. Alla vetreria ho contato undici strumenti nella prima release: leggi le zone del forno, leggi il rapporto di rottame per lotto, leggi il takt time per stazione, proponi un cambio di velocità di estrazione, proponi uno spostamento del cambio formato, leggi i tre ordini aperti con le loro penali, scrivi una nota per il capoturno, chiama il tecnico del forno, e altri due che ho dimenticato. Nessuno è intelligente. Insieme sono la differenza tra un sistema che vede la deriva e un sistema che può fare qualcosa.

## Parlare la lingua della fabbrica

L'ultima cosa che uno studio deve stabilire è il vocabolario, ed è quella che i consulenti saltano perché sembra un dettaglio.

Ogni fabbrica ha le sue parole. Alla vetreria, un lotto di rottame non è "materiale riciclato"; è *rottame*, ed è classificato per colore e per provenienza, e la classificazione conta perché il rottame verde in un lotto flint è un difetto. Un turno non è "turno A"; è *mattina*, *pomeriggio*, *notte*, e il turno di notte ha le sue convenzioni su chi chiama chi. Uno scarto non è "difetto di qualità"; è uno di diciannove codici motivo, e il diciannovesimo, *altro*, è dove finisce tutto quando nessuno vuole scegliere.

Dal costruttore di macchine, un sottoassieme non è un "componente"; è un *gruppo*, e la parola porta con sé un'implicazione su chi ne è responsabile. Una modifica non è un "ECO"; è una *variante*, e ce ne sono di due tipi, una che paga il cliente e una che assorbe l'azienda, e la differenza è tutta la discussione.

Uno strumento che parla la lingua del fornitore costringe la fabbrica a tradursi. L'ho visto succedere, ed è costoso in un modo che non compare mai in un budget di progetto. L'operatore legge "difetto di qualità" sullo schermo, pensa "non è questo", sceglie il codice più vicino, e il dato diventa una bugia che tutti hanno accettato di raccontare. Sei mesi dopo il responsabile qualità fa un diagramma di Pareto e scopre che la prima causa di scarto è *altro*, al trentuno per cento, e nessuno sa dire che cosa sia, perché il sistema non aveva una parola per dirlo.

Lo strumento è il posto dove vive il vocabolario. I suoi parametri hanno i nomi della fabbrica, i suoi codici motivo sono i diciannove della fabbrica, i suoi turni sono *mattina* e *pomeriggio* e *notte*. Sembra cosmetica. Non lo è. È la differenza tra un sistema che registra ciò che è successo e un sistema a cui si può fare una domanda nella lingua in cui la risposta verrà usata. Quando l'agente decide di rallentare la velocità di estrazione, non scrive "adeguamento applicato al parametro di processo". Scrive ciò che avrebbe scritto il capoturno, nel quaderno di turno, con le parole della fabbrica, ed è per questo che il capoturno lo legge.

## L'obiezione sulla scala

L'obiezione è pratica e viene da chiunque abbia gestito un'azienda di software. *Se ogni azienda ha il suo strumento, non c'è un prodotto. C'è una consulenza con un compilatore. Due fabbriche non girano mai con lo stesso software, l'assistenza è un incubo, e il conto non finisce mai.*

È un'obiezione seria, e la risposta onesta ha tre parti.

La prima è che anche l'alternativa non finisce mai. Un documento di requisiti di quattrocento pagine non è gratis. Ci vuole un anno per scriverlo, è obsoleto il giorno in cui viene firmato, e produce un'implementazione che la fabbrica non può cambiare senza chiamare il fornitore. Ho letto quei documenti. Sono scritti al passivo, descrivono un'azienda che non esiste, e la loro vera funzione è proteggere entrambe le parti dalla discussione che dovrebbero avere. Lo strumento su misura costa meno del documento, perché il documento è la descrizione di uno strumento e lo strumento è lo strumento.

La seconda è che lo strumento è piccolo perché l'host è grande. Gli undici strumenti della vetreria arrivavano a circa millenovecento righe di codice. Quelli del costruttore a duemilatrecento. Non è un prodotto; è una pagina di aritmetica. Ciò che lo rende possibile è che tutto ciò che è difficile --- il modello, la memoria, lo scheduler, il ponte vocale, il motore dei documenti, la sandbox, il registro di audit --- sta nella piattaforma, condiviso da ogni cliente, mantenuto una volta. La scala è nell'host. L'adattamento è nello strumento. Un'azienda che provasse a farlo senza un host condiviso starebbe scrivendo un sistema operativo di fabbrica per ogni cliente, e morirebbe, e se lo meriterebbe.

La terza parte è la disciplina, ed è la parte che metterei in un contratto. Uno strumento che cresce oltre una certa dimensione è il segno che lo studio era sbagliato, non che lo strumento deve crescere. La mia regola pratica è duemila righe e venti strumenti per una prima release, e una revisione trimestrale di due giorni da lì in avanti. Se una fabbrica ha bisogno di più, il problema non è lo strumento. È un processo che nessuno ha deciso, e allo strumento viene chiesto di deciderlo per caso, nel codice, senza una riunione. È così che il software su misura diventa una prigione: non perché è su misura, ma perché è su misura di un processo che non è mai stato progettato.

Quindi la risposta all'obiezione è che lo strumento su misura non è l'opposto di un prodotto. È l'ultimo miglio di un prodotto, e l'ultimo miglio è dove sono sempre stati tutto il valore e tutto il costo. Un abito di serie non sta bene a nessuno e costa poco. Un abito su misura sta bene a una persona e costa di più. Quello che l'industria vende da trent'anni è un abito di serie con il numero di telefono di un sarto, e il numero di telefono è la consulenza che non finisce mai.

## La cucitura

C'è un'ultima cosa da dire sugli strumenti, ed è il motivo per cui appartengono all'anatomia di un decisore e non a un capitolo sull'integrazione.

Uno strumento è una cucitura. Da un lato c'è l'azienda: le sue parole, i suoi formati, le sue regole, la sua storia, la sua idea di che cosa è un turno. Dall'altro c'è l'agente: un ragionatore generale con una memoria, nessuna conoscenza locale e nessuna mano. Lo strumento è l'unico posto dove i due si incontrano, e poiché è l'unico posto, è anche il posto dove il confine può essere ispezionato. Puoi leggere lo strumento. Puoi vedere che cosa può toccare. Puoi cambiarlo senza cambiare l'agente, e puoi cambiare l'agente senza cambiare lo strumento, e la cucitura tiene.

Questo è il significato pratico della frase nel titolo. Il mestiere non è il software. Il mestiere è sapere quali nove decisioni portano il denaro, come la fabbrica le chiama, e che cosa avrebbe fatto una persona. Lo strumento è dove quella conoscenza viene scritta in una forma che una macchina può eseguire. Un'azienda che ha fatto lo studio può costruire lo strumento in un mese. Un'azienda che non ha fatto lo studio passerà un anno a costruire uno strumento per le nove decisioni sbagliate, e sarà uno strumento molto buono.

Alla vetreria, il primo strumento che ho visto cadere nella cartella è stato quello che legge il rapporto di rottame per lotto. È comparso nella cartella, e mezzo minuto dopo restituiva un numero che il capoturno stimava a occhio da anni. L'ha guardato, e poi ha detto la cosa che ogni fabbrica dice quando il dato finalmente arriva nella sua lingua: "Non è quello che pensavo fosse."

Lo strumento legge i dati. Ma i dati, prima di essere letti, devono avere una forma, e la maggior parte della forma in una fabbrica è sbagliata. Il prossimo capitolo parla della forma.
