# Capitolo 9 --- La forma dei dati

Nel reparto imbottigliamento di Acque Alpina, in Trentino, c'è uno schermo alla fine della linea che Irene Dallago chiama il muro dei numeri. È un grande monitor montato all'altezza degli occhi accanto al palettizzatore, e mostra circa quaranta valori in una griglia, ognuno con un nome di tag, un valore corrente e un piccolo quadrato colorato che è verde a meno che qualcosa non vada storto. Ventiquattromila bottiglie all'ora passano davanti ad esso. La linea è rumorosa, la luce è bianca, e lo schermo è l'unica cosa nel reparto che non si muove.

Ho passato un pomeriggio davanti ad esso con una stampa dell'elenco dei tag dello storico, che è lunga quattrocento pagine, e ho giocato a un gioco che raccomando a chiunque voglia capire perché i progetti di integrazione falliscono. Indicavo un tag e chiedevo cosa misurasse. La maggior parte delle volte Irene lo sapeva. A volte non lo sapeva, e chiamava il tecnico di manutenzione, e lui lo sapeva. Due volte abbiamo dovuto chiamare qualcuno che era andato in pensione.

Il tag che ha posto fine al gioco si chiamava `AI_1047`. Si trovava in mezzo a un gruppo di ingressi analogici sulla linea di carbonatazione, e il suo valore era zero. Era zero da molto tempo. Irene pensava fosse un trasmettitore di pressione. Il registro di manutenzione, che è un foglio di calcolo tenuto dal tecnico e riconciliato l'ultima volta nel 2019, diceva che il trasmettitore su quel loop era stato sostituito nel 2018 e il nuovo era stato cablato a un ingresso diverso, e che il vecchio canale era stato lasciato nel programma perché rimuoverlo richiedeva un download, e un download richiedeva un fermo impianto, e il fermo non era mai stato programmato per quel motivo.

Così `AI_1047` aveva scritto uno zero ogni secondo dal 2018. Lo storico ne aveva conservato ognuno. Otto anni, a un campione al secondo, sono circa duecentocinquanta milioni di zeri, ed erano conservati con la stessa cura della temperatura del pastorizzatore, compressi nello stesso archivio, backuppati sullo stesso disco, e copiati ogni venerdì su un disco che qualcuno porta a casa.

Ho fatto la domanda ovvia. "Perché lo storico lo conserva?"

"Perché nessuno gli ha detto di non farlo," ha detto Irene.

Questa è la condizione dei dati industriali in una frase. La fabbrica non è a corto di dati. È a corto di significato, e le due cose non sono la stessa carenza.

## Otto anni di zeri

Gli zeri sono divertenti per circa un minuto, e poi non lo sono più, perché sono un sintomo di un problema strutturale che costa più di qualsiasi singolo progetto in questo libro.

Uno storico è una macchina per conservare numeri. È molto bravo a farlo. Non sa cosa sia un numero. Sa che un tag esiste, che ha un nome, che ha un tipo di dato, che ha un timestamp, e che è arrivato un valore. Conserva il valore sia che il trasmettitore sia vivo, morto, disconnesso, o che stia riportando un codice di errore come numero. Lo conserva sia che il tag sia stato rinominato nel PLC, nel qual caso conserva il vecchio nome e i nuovi valori, sia che lo stesso segnale fisico sia stato mappato su due tag, nel qual caso conserva entrambi e sono in disaccordo per un offset di calibrazione che nessuno ricorda.

Ho visto uno stabilimento dove lo stesso misuratore di portata era mappato su tre tag, e i tre erano usati da tre report diversi, e i report erano stati in disaccordo per quattro anni. Il disaccordo era stato notato, discusso e risolto con una regola pratica: usare quello del report di produzione, perché è quello che vede il cliente. Quella regola è una decisione, ed è stata presa da nessuno, e vive nella testa di un pianificatore che andrà in pensione l'anno prossimo.

Il costo di questo non è lo storage. Lo storage è economico, e duecentocinquanta milioni di zeri costano meno della macchina del caffè. Il costo è in ogni analisi che deve essere detta, da una persona, quali dei quarantamila numeri possono essere considerati attendibili. Quella conversazione avviene in ogni stabilimento, ogni settimana, ed è la ragione per cui un data scientist che entra in un produttore dura circa un anno. I dati ci sono. Non significano solo nulla, e la persona che sa cosa significano è la persona che sta per andare in pensione.

## La libbra e il newton

La mattina del 23 settembre 1999, una navicella chiamata Mars Climate Orbiter arrivò su Marte dopo nove mesi di volo e non passò sopra l'atmosfera come previsto. Ci entrò dentro. La missione fu persa, e il costo fu di centoventicinque milioni di dollari.

La causa, quando fu trovata, fu un'unità di misura. I dati del propulsore che un fornitore fornì al team di navigazione erano in libbra-forza secondo. Il software di navigazione che li consumava si aspettava newton-secondo. I due numeri differiscono di un fattore di circa quattro e mezzo, e l'errore, applicato a ogni piccola accensione del propulsore durante nove mesi di navigazione inerziale, si accumulò in una traiettoria che era fuori abbastanza da distruggere la navicella. Non fu un fallimento della fisica, o dell'ingegneria, o della competenza di qualcuno nel proprio dominio. Fu un fallimento al confine tra due domini che avevano ciascuno fatto il proprio lavoro correttamente e non si erano accordati su cosa significasse un numero.

Ho pensato a quella missione più di qualsiasi altro evento nella storia del software, perché la versione industriale accade ogni giorno, silenziosamente, in un foglio di calcolo che nessuno possiede.

La vetreria compra rottame di vetro alla tonnellata e il forno viene caricato in chilogrammi, e la conversione è 1.000, ed è corretta, ed è scritta in tre posti. La linea di imbottigliamento misura lo sciroppo in litri all'ora e la ricetta è in grammi per litro, e la densità è una funzione della temperatura, e la funzione è in un raccoglitore. Un fornitore di un costruttore di macchine quotano un peso di getto in chilogrammi e il progetto è in millimetri e la densità della ghisa è 7,2 grammi per centimetro cubo, e la persona che lo sa è quella che c'è da più tempo. Nessuna di queste è un disastro. Ciascuna è un posto dove un numero può essere sbagliato di un fattore, e il fattore è invisibile, perché il numero sembra un numero.

L'orbiter di Marte è la versione di questo che ha fatto i giornali. La versione della fabbrica è un lotto di 2.400 chilogrammi che è stato caricato con 2.400 libbre, che è un lotto di 1.089 chilogrammi, e il reattore non è traboccato, e la resa è stata bassa, e l'indagine ha richiesto tre settimane ed è finita con una nota in una procedura. Questo è il costo ordinario di un'unità mancante: non una navicella spaziale, solo un brutto mese.

## Quattro protocolli e uno spazio dei nomi

La fabbrica ha risolto il problema del trasporto per quarantacinque anni, e lo ha risolto bene. Il problema che non ha risolto è il problema del significato, e la differenza tra i due è la differenza tra un servizio postale e una rubrica.

Modbus apparve nel 1979, da Modicon, ed è il motivo per cui una macchina del 1985 può ancora essere letta da un sistema del 2026. È un protocollo di economia sorprendente: un numero di registro, un codice funzione, un valore, un checksum. Non ha concetto di nome di tag, unità o timestamp. Ha un numero e un indirizzo, e tutto il resto è una convenzione su cui due ingegneri si sono accordati una volta, in una stanza, e hanno scritto in un documento che ora è in un cassetto.

OPC apparve nel 1996 e mise un nome sul registro. Fu costruito sulle tecnologie Windows dell'epoca, e fece per gli anni '90 ciò che Modbus aveva fatto per gli anni '80: rese i dati raggiungibili da software che non era il software della macchina stessa. Poi, nel 2006, arrivò OPC UA, standardizzato successivamente come IEC 62541, e fece tre cose contemporaneamente. Spostò il protocollo fuori da Windows. Aggiunse sicurezza, così che un client potesse autenticarsi e un messaggio potesse essere cifrato. E aggiunse un modello informativo, che è la parte che conta qui: OPC UA non trasporta solo un valore, trasporta il tipo di cosa a cui il valore appartiene, e il tipo può avere una struttura, e la struttura può dire che questa è una temperatura in gradi Celsius appartenente a una zona di un forno.

MQTT arrivò nel 1999, da un problema negli oleodotti, ed è un protocollo publish-and-subscribe: un dispositivo pubblica su un argomento, e chiunque si sia iscritto a quell'argomento lo riceve. È leggero, sopravvive a reti scadenti, ed è il motivo per cui un sensore con una batteria può riportare dati per un anno. Sopra di esso, la Eclipse Foundation pubblicò una specifica chiamata Sparkplug, che aggiunge un modello di stato e una struttura di argomenti, così che un sottoscrittore possa sapere non solo che un valore è arrivato ma se il dispositivo che lo ha inviato è online, e che tipo di dispositivo è.

Quattro protocolli, quattro epoche, e uno stabilimento avrà tutti e quattro in esecuzione contemporaneamente, perché le macchine durano trent'anni e i protocolli no. Questo non è un problema da risolvere; è una condizione da gestire. Lo strumento di gestione è una convenzione di denominazione, e l'industria si è stabilita su un nome per essa: lo spazio dei nomi unificato.

L'idea è abbastanza semplice da essere enunciata in una frase e abbastanza difficile da realizzare che la maggior parte degli stabilimenti non la finisce mai. Ogni risorsa ha un percorso. Ogni segnale ha un nome all'interno di quel percorso. Il percorso è costruito dalla gerarchia dello stabilimento stesso --- sito, area, linea, macchina, componente --- ed è lo stesso percorso nel PLC, nel gateway, nello storico e nell'agente. C'è un nome per la temperatura di uscita del pastorizzatore, ed è lo stesso nome nella dashboard, nel registro di lotto e nella query che l'agente scrive alle tre del mattino.

Il motivo per cui questo è difficile non è tecnico. È che la convenzione di denominazione costringe lo stabilimento a decidere cosa siano le sue risorse. Il pastorizzatore è una risorsa o quattro? La seconda testa di riempimento è un componente della riempitrice o una risorsa a sé stante? La risposta dipende da cosa vuoi chiedere, e cosa vuoi chiedere dipende da cosa vuoi decidere, il che ci riporta all'inventario delle decisioni e alle nove decisioni che portano i soldi.

![Diagram](../../assets/diagrams/d09-data-path.IT.svg)

## Tre strati di significato

Quindi la forma dei dati ha tre strati, e uno stabilimento che ha solo il primo è uno stabilimento con uno storico e senza memoria.

Il primo strato è il segnale: un numero, a un momento, da un canale. Questo è ciò che Modbus ti dà, ed è ciò che lo storico conserva, ed è necessario e insufficiente.

Il secondo strato è il tag: un nome, un'unità, un tipo, un intervallo. Questo è ciò che OPC UA ti dà, ed è ciò che lo spazio dei nomi unificato organizza. Un tag è una promessa che il numero significa qualcosa di specifico: questa è una temperatura, in gradi Celsius, dell'uscita del pastorizzatore, ed è previsto che sia tra 72 e 78, e se è 400 il trasmettitore è rotto piuttosto che il latte.

Il terzo strato è la relazione: questo tag appartiene a questa risorsa, questa risorsa stava eseguendo questo ordine, questo ordine appartiene a questo cliente, questo lotto ha consumato questo lotto di rottame di vetro da questo fornitore. Questo è lo strato che una gerarchia non può contenere, perché una gerarchia è un albero e il mondo è un grafo. Il pastorizzatore appartiene alla linea, e la linea appartiene al sito, e questo è un albero. Ma il lotto che ha girato sulla linea martedì ha consumato materiale da tre lotti, uno dei quali è stato usato anche su una linea diversa lunedì, e questo è un grafo, e nessuna quantità di indentazione lo renderà un albero.

Questo è ciò che le persone intendono quando dicono knowledge graph, e la frase è stata rovinata dai fornitori che la usano per significare un database con un logo diverso. La definizione utile è modesta: un insieme di oggetti e un insieme di relazioni nominate tra di loro, interrogabile in entrambe le direzioni. Quali lotti hanno usato rottame di vetro da questo fornitore? Quali macchine hanno toccato questo lotto? Quali clienti hanno ricevuto prodotto realizzato nel turno di notte del 14 marzo? Una gerarchia risponde alla prima domanda solo se sai già dove cercare. Un grafo risponde perché la relazione è una cosa che esiste, con un nome, e può essere attraversata da entrambe le estremità.

L'agente ha bisogno di tutti e tre gli strati, e li ha bisogno per una ragione facile da trascurare. Non li ha bisogno per disegnare un grafico. Li ha bisogno per fare un'inferenza che un umano fa senza accorgersene. Quando il forno deriva e il rapporto di rottame è alto, una persona nello stabilimento pensa: il rottame è venuto dal lotto che è stato frantumato lunedì, e il rottame di lunedì aveva più verde, e il rottame verde cambia il comportamento di fusione. Quella catena ha quattro anelli, e ogni anello è una relazione, e l'agente può seguirla solo se le relazioni sono scritte. Se non lo sono, l'agente ha una temperatura e un numero e nessun modo per unirli, e farà ciò che ha fatto il MES: sollevare un allarme e aspettare.

C'è una quarta cosa nella forma, ed è il tempo. Un campione è un valore in un istante. Un evento è un cambiamento di stato con un inizio e una fine: la macchina si è fermata alle 03:12 e è ripartita alle 03:21. La maggior parte degli stabilimenti conserva campioni e deriva eventi, e la derivazione è dove avvengono le discussioni, perché un fermo di nove minuti e un fermo di nove minuti e un secondo sono lo stesso fermo per una persona e due record diversi per un report. L'agente ha bisogno dell'evento, perché l'evento è ciò di cui tratta una decisione, e l'evento deve essere conservato con la sua ragione e non solo con la sua durata.

L'ultimo pezzo della forma è quello che trasforma i dati in un insegnante. In uno stabilimento che produce lo stesso prodotto bene, alcuni lotti sono migliori di altri, e la differenza non è un mistero: è un insieme di condizioni che erano presenti e non sono state registrate come importanti. L'industria chiama il migliore di essi golden batch, un termine che deriva dalla fermentazione e si è diffuso a tutto. Un golden batch è un esempio etichettato, e un esempio etichettato è ciò di cui un modello ha bisogno. Lo stabilimento li ha generati per anni, nello storico, non etichettati, accanto a duecentocinquanta milioni di zeri.

## L'obiezione sui quarantamila tag

L'obiezione è quella che sento da ogni responsabile IT che ci è già passato, ed è del tutto ragionevole.

*La semantica è un lusso. Abbiamo quarantamila tag, seimila dei quali attivi, e nessun budget per nominarli. Ci stai chiedendo di passare due anni su un progetto di denominazione prima di ottenere una singola decisione. E il knowledge graph è un diagramma del fornitore che diventa un database che nessuno interroga.*

Entrambe le metà hanno ragione, ed entrambe hanno una risposta che non è "fallo comunque."

La prima risposta è che non nominate quarantamila tag. Nominate le risorse, e poi nominate i segnali da cui dipende l'inventario delle decisioni. Ad Acque Alpina, l'inventario è risultato di trentatré decisioni, e i segnali di cui quelle decisioni hanno bisogno sono arrivati a circa quattrocento. Quattrocento tag con un'unità, un intervallo e una relazione sono un mese di lavoro per due persone, non due anni. Le altre cinquemilaseicento possono rimanere nello spazio dei nomi con un nome generato e nessun significato dichiarato, ed è onesto: sono disponibili per una domanda futura e nessuno ha ancora affermato che significano qualcosa.

La seconda risposta è che il grafo deve guadagnarsi il suo posto rispondendo a una domanda che la gerarchia non può. Alla vetreria, la domanda era: quali lotti negli ultimi novanta giorni hanno usato rottame di vetro dal fornitore il cui materiale è cambiato a marzo? Questa domanda non ha risposta in un albero, e ha richiesto undici minuti per ricevere risposta in un grafo, e la risposta ha cambiato una decisione di acquisto. Se uno stabilimento non riesce a nominare una domanda come questa, non dovrebbe costruire un grafo. Dovrebbe costruire lo spazio dei nomi e fermarsi, e i soldi che risparmia sono reali.

C'è una terza risposta, ed è quella su cui insisterei. La forma dei dati non è un progetto con una fine. È un'abitudine che lo stabilimento mantiene, come mantiene un programma di taratura. Ogni nuova macchina aggiunge tag. Ogni nuovo cliente aggiunge una relazione. Se nessuno possiede la forma, essa decade, e tra cinque anni lo stabilimento avrà un secondo `AI_1047`, e sarà un trasmettitore diverso, e gli zeri saranno nuovi.

## Cosa l'agente richiede

Voglio chiudere con ciò che l'agente fa effettivamente con tutto questo, perché la forma è facile da scambiare per una preferenza estetica.

Alle tre del mattino, alla vetreria, l'agente vede una deriva sulla zona quattro del forno. Ha una temperatura, che è un segnale. Ha una zona, che è un tag con un'unità e un intervallo. Ha il lotto che è stato caricato mezz'ora prima, il rapporto di rottame di quel lotto, il fornitore di quel rottame, l'ordine in corso, il cliente che aspetta, e le ultime quattro volte che è successo, con cosa è stato fatto e quanto è costato. Queste sono relazioni, e sono la differenza tra un allarme e una decisione.

Niente di tutto ciò è possibile se il lotto è una stringa in un campo di commento, il fornitore di rottame è un nome in un ordine d'acquisto che non è mai stato unito al lotto, e la zona si chiama `AI_1047`. L'agente non è magia. È un ragionatore con una memoria, e un ragionatore senza forma è una macchina che produce frasi sicure su nulla.

Ad Acque Alpina, prima di lasciare il reparto, Irene ha chiesto al tecnico di manutenzione di programmare il download che avrebbe rimosso `AI_1047` dal programma. Ha detto che l'avrebbe fatto, durante il fermo estivo. Poi ha detto qualcosa di meglio: "Ma dovremmo controllare quanti altri sono come lui."

Hanno controllato. C'erano sessantuno. Questo è il numero che metterei sulla prima pagina di qualsiasi progetto dati: non quarantamila tag, non otto anni di storia, ma sessantuno canali che scrivono un numero che nessuno ha guardato dal 2018. Lo stabilimento non ha bisogno di un lago più grande. Ha bisogno di una bugia più piccola.

Ora l'agente può vedere lo stabilimento, e lo stabilimento può essere interrogato con le sue stesse parole. La prossima domanda è cosa l'agente osserva, e con quale frequenza decide, e cosa fa alle tre del mattino quando nessuno è sveglio per essere consultato.
