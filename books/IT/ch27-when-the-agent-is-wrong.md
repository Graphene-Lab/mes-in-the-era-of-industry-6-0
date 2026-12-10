# Capitolo 27 --- Quando l'agente ha torto

Il numero sullo schermo diceva 72,42 millimetri, e la specifica diceva 72,00 a 72,30, e il vetro era 72,02.

Erano le dieci meno dieci del mattino del quattordici maggio, all'estremità fredda della linea di formatura alla Vetreria Bosco, e il calibro che misura il diametro del bordo di ogni quarto bicchiere stava derivando da sei settimane in un modo che nessun calibro ammette mai. Il calibro non era rotto. Stava misurando, accuratamente, con una costante che era stata corretta a marzo e aveva smesso di esserlo ad aprile, e la costante viveva nel MES come offset di calibrazione, e l'offset di calibrazione era stato aggiornato da un laboratorio di Bergamo il due maggio e inviato allo stabilimento come certificato, che era arrivato via email, e che una persona aveva archiviato.

L'agente ha bloccato il lotto. Lotto 24-0514, settantaduemila bicchieri per una catena di negozi di articoli per la casa, ordine SO-9104, finestra di consegna il quindici maggio. La busta dice che un lotto fuori tolleranza viene bloccato, e lo dice in una riga, e la riga era stata scritta in un'officina nel 2023 da cinque persone che erano tutte d'accordo che uno stabilimento che spedisce vetro fuori tolleranza a una catena di distribuzione merita ciò che riceve.

Il blocco era corretto secondo la regola e sbagliato riguardo al vetro. È durato trenta ore e quaranta minuti, e è costato all'azienda quarantaseimila euro, ed è partito due giorni in ritardo, ed è il motivo per cui esiste questo capitolo.

## Le trenta ore

Alle 09:40 il calibro ha segnalato il lotto. Alle 09:41 l'agente ha fermato la stazione di imballaggio e bloccato i pallet alla stampante di etichette, che è il posto più economico per fermare un pallet, perché nulla è stato stampato e nulla è uscito.

Alle 10:10 l'estremità fredda si è fermata, e questa è la parte che nessuno aveva considerato. Un forno per vetro non può fermarsi, quindi la linea continua a produrre bicchieri che ci sia o meno un posto dove metterli. L'area di spedizione contiene circa un turno di produzione. I pallet bloccati erano lì, e dietro di loro i pallet che non potevano essere etichettati, e alle dieci e dieci non c'era più spazio sul pavimento, e la linea si è fermata con il forno a temperatura, che è lo stato più costoso in cui una vetreria può trovarsi.

Alle 11:00 Elia Gatti, che era entrato alle sei e era al suo secondo caffè, ha detto la frase che la revisione avrebbe ripreso. L'ha detta al capo turno e all'ufficio qualità, e l'ha detta nel modo semplice di un uomo che ha guardato dieci milioni di bicchieri: "Il calibro legge largo. Il calibro di riferimento passa. C'è qualcosa che non va nel calibro."

Aveva ragione. Il calibro di riferimento alla stazione cinque è un anello d'acciaio che un bicchiere attraversa o non attraversa, e aveva superato ogni campione per tutta la mattina, e il campione era un bicchiere ogni cinquanta, registrato su un foglio di carta. Nessuno aveva motivo di dubitare del calibro, perché il calibro era lo strumento e il calibro di riferimento era un'abitudine, e perché la persona che avrebbe potuto collegare le due cose era in piedi all'estremità fredda con una tavoletta e nessun canale verso il sistema.

Alle 16:20 del giorno successivo, un tecnico qualità a cui era stato chiesto di controllare il calibro dal responsabile della manutenzione, che era stato chiesto da Gatti, ha trovato il certificato nella casella di posta dell'ufficio qualità, datato due maggio, con un nuovo offset di più 0,02 millimetri dove il sistema teneva più 0,40. Il sistema aveva aggiunto quattro decimi di millimetro a ogni misurazione per dodici giorni. Il lotto è stato rilasciato alle 18:10, ri-ispezionato a mano a un ritmo di un bicchiere ogni dieci, e spedito il diciassette.

Ecco il registro, così come è stato letto alla revisione.

```
05-14 09:40:12  gauge GD-3 rim 72.42 > USL 72.30; lot 24-0514 held
05-14 09:40:12  confidence 0.91; sources: GD-3 (last 400 readings), spec 72.00-72.30
05-14 09:41:30  action: packing stopped; 62 pallets blocked at label print
05-14 10:10:44  dispatch area full; cold end stopped; furnace at temperature
05-15 16:20:07  certificate 2025-05-02 found: offset +0.02, system holds +0.40
05-15 18:10:00  lot released after 10 percent manual re-inspection; zero rejects
```

Sei righe, e la quarta è quella che è costata la giornata. L'agente non ha fermato l'estremità fredda. Lo stabilimento ha fermato l'estremità fredda, perché non c'era dove mettere il vetro, e la decisione di tenere la linea in funzione non è stata di nessuno, perché nessuno era stato interpellato.

L'aritmetica vale la pena di essere seguita, perché è l'aritmetica di ogni cattiva decisione in questo libro.

Ventiquattr'ore di estremità fredda ferma sono 48.000 bicchieri a €0,42 di contributo, che sono €20.160. La ri-ispezione manuale di 72.000 bicchieri, in straordinario, su due turni, è €6.900. Due camion a tariffe premium per recuperare due giorni è €4.300. Il credito del cliente per la finestra mancata è €12.000, che è generoso da parte loro ed è stato negoziato da un direttore commerciale che non ne ha goduto. Due cambi di sequenza, per riempire il programma dietro la linea ferma, sono €2.520. Il totale è €45.880, e il rapporto di incidente lo ha arrotondato a €46.000, che è il numero che è andato al proprietario e il numero che questo capitolo userà.

## Tre fallimenti, una forma

Il primo istinto dello stabilimento, nella settimana successiva, è stato dire che l'agente aveva fallito. Non era così. Aveva fatto esattamente ciò che gli era stato detto, con un fatto falso, e il fatto era stato falso in un sistema che nessuno aveva controllato. Questo è un fallimento dell'informazione dello stabilimento, e l'agente è stato il luogo in cui è emerso, il che non è la stessa cosa del luogo in cui è iniziato.

Per capire perché questa distinzione è importante, aiuta guardare tre fallimenti in cui il software stava anche facendo ciò che gli era stato detto, e dove il costo non era di €46.000.

Tra il 1985 e il 1987, una macchina per radioterapia chiamata Therac-25 ha ferito sei pazienti negli Stati Uniti e in Canada, e almeno tre di loro sono morti. La macchina aveva due modalità, una modalità elettronica a bassa energia e una modalità a raggi X ad alta energia, e una piattaforma girevole che ruotava il bersaglio corretto nel fascio. In certe sequenze, quando un operatore modificava la prescrizione rapidamente, il software accettava il cambiamento prima che la piattaforma si fosse mossa, e la macchina erogava un fascio elettronico ad alta energia senza il diffusore che lo rendeva sicuro, e il paziente riceveva una dose molte volte superiore a quella prevista. La console mostrava un codice, e il codice era uno che gli operatori avevano già visto, e il messaggio della macchina diceva *malfunzionamento* e poi, in alcune occasioni, permetteva al trattamento di continuare.

Il dettaglio che ha reso la Therac-25 un caso di studio piuttosto che un incidente è che la macchina precedente, la Therac-20, aveva interblocchi hardware che rendevano lo stesso errore impossibile. Gli interblocchi sono stati rimossi dalla 25 perché il software ora doveva gestirlo. Il software era stato scritto per la 20, dove gli interblocchi esistevano, e aveva ereditato l'assunzione senza ereditare la protezione.

Nell'ottobre 2018 e nel marzo 2019, due Boeing 737 MAX sono precipitati, il volo Lion Air 610 da Giacarta e il volo Ethiopian Airlines 302 da Addis Abeba, e 346 persone sono morte. Il sistema coinvolto si chiamava MCAS, e il suo scopo era far sì che un aereo con motori grandi montati anteriormente si comportasse in beccheggio come l'aereo che sostituiva. MCAS leggeva un singolo sensore di angolo di attacco. Quando quel sensore falliva, il sistema spingeva il muso verso il basso, ripetutamente, e i piloti non potevano vedere cosa lo stesse facendo, perché non c'era una luce nella cabina che dicesse MCAS, e non erano stati addestrati su di esso, e il manuale non lo descriveva. Hanno contrastato con l'esclusione del trim dello stabilizzatore, come erano stati insegnati, e il sistema è tornato.

Il primo agosto 2012, nel mercato azionario di New York, un broker chiamato Knight Capital ha distribuito nuovo software su otto server. Sette lo hanno ricevuto. L'ottavo ha tenuto una vecchia versione, in cui una funzione che era stata dormiente per anni era ancora attiva, e la funzione ha iniziato a inviare ordini che nessuno aveva intenzione di inviare. In circa quarantacinque minuti l'azienda ha perso 440 milioni di dollari, e non è sopravvissuta come azienda indipendente. La causa non è stata un bug nel nuovo codice. È stata una distribuzione che aveva un confine, e il confine era nel posto sbagliato.

Tre fallimenti, tre industrie, tre decenni, e una forma. In ciascuno di essi, un sistema ha ricevuto autorità che le persone intorno non potevano vedere, non potevano controllare, e non potevano riprendere in tempo. Gli interblocchi della Therac sono stati rimossi perché si diceva che il software li coprisse. L'autorità del MAX era nascosta ai piloti che dovevano pilotarlo. L'ambiente di test di Knight e il suo ambiente di produzione erano separati da un'abitudine piuttosto che da un muro.

La forma ha un nome nella letteratura sulla sicurezza, e il nome non è *errore software*. È *autorità senza visibilità*. Un sistema può essere sbagliato, e un sistema sbagliato che una persona può vedere è un incidente; un sistema sbagliato che una persona non può vedere è una catastrofe, perché la competenza della persona, che è l'ultima linea di difesa, non ha nulla con cui lavorare. L'operatore della Therac ha visto un codice e non aveva modo di sapere cosa significasse. Il pilota del MAX ha visto un aereo che si inclinava verso il basso e non aveva modo di sapere perché. L'ingegnere di Knight è andato a casa credendo che otto server avessero il nuovo codice.

Il blocco della Vetreria Bosco è il più lieve dei quattro e il più istruttivo, perché nulla era nascosto e nessuno è morto. L'agente ha detto cosa stava facendo, perché, e con quale confidenza. Il fallimento è stato che la confidenza riguardava la misurazione e non lo strumento, e che lo stabilimento non aveva modo di mettere la frase di un uomo — *il calibro di riferimento passa* — nello stesso posto del numero.

## I cinque controlli

La revisione ha avuto luogo il ventotto maggio, nella sala riunioni accanto all'ufficio vendite, con cinque persone: Ferrero, Gatti, Bianchi, il responsabile della manutenzione e l'ingegnere che aveva costruito il modello. È durata due ore e quaranta minuti, e ha prodotto cinque cambiamenti, e sono i cinque controlli che questo libro difenderà per il resto della sua vita.

![Diagram](../../assets/diagrams/d22-governance.IT.svg)

Il primo è l'involucro, che è l'elenco di ciò che l'agente può decidere da solo. Non è cambiato nel suo principio ed è cambiato in una clausola. Un lotto non può più essere bloccato su un singolo strumento. Un blocco richiede corroborazione: una seconda misurazione, da uno strumento diverso, entro sessanta minuti, e se il secondo strumento non è d'accordo, il blocco diventa una decisione umana e la linea continua a funzionare mentre viene presa. La clausola non è costata nulla da scrivere e avrebbe risparmiato €46.000, che è la definizione di un buon controllo.

Il secondo è la regola delle due chiavi, che è l'elenco di ciò che richiede una persona. Qualsiasi azione con un costo superiore a €5.000, qualsiasi azione che fermi la linea per più di un'ora, e qualsiasi azione che tocchi una promessa al cliente ora richiede una seconda chiave: un essere umano nominato, notificato entro quindici minuti, che può approvare, modificare o rifiutare. La regola non è un veto sull'agente. È un requisito che una decisione con un prezzo elevato abbia due persone dentro, cosa che lo stabilimento già faceva per un bonifico bancario e non aveva mai fatto per una linea ferma.

Il terzo è il registro delle decisioni, che è ciò che l'agente deve essere in grado di spiegare. Il registro esisteva già. Ciò che è cambiato è ciò che deve contenere: le fonti, con timestamp; la confidenza, e di cosa la confidenza riguarda; le alternative considerate e perché sono state rifiutate; e qualsiasi dissenso umano, registrato come dissenso e non come rumore. Quest'ultimo punto è quello a cui la revisione teneva di più, perché la frase di Gatti alle undici era stata la risposta corretta e non aveva lasciato traccia. Lo stabilimento ora ha un pulsante alla scatola del vetro che scrive un dissenso nel registro, con un nome e un'ora, e l'agente deve riconoscerlo prima di agire sullo stesso argomento di nuovo.

Il quarto è il kill switch, che è come fermarlo. Ce n'era uno, nel senso che il capo turno aveva l'autorità di annullare l'agente, e ha fallito nel modo in cui queste cose falliscono: l'autorità era reale, il pulsante era una voce di menu a tre livelli di profondità in uno schermo che il capo turno non usava, e nessuno aveva mai fatto pratica. Ora è un pulsante fisico accanto al terminale MES, rosso, etichettato in italiano, e fa una cosa: mette l'agente in modalità solo-consiglio per il resto del turno, senza discussione e senza conferma. Lo stabilimento lo esercita due volte l'anno, di martedì, per quattro minuti, come esercita l'allarme antincendio.

Il quinto è la revisione, che è come lo stabilimento impara. Una volta al mese, per un'ora, cinque persone guardano le dieci decisioni con la confidenza più bassa, ogni blocco e ogni annullamento, e pongono una domanda: era giusta? La presidenza non è dell'ingegnere che ha costruito l'agente, perché un uomo non può auditare il proprio modello, e i verbali vanno al proprietario, che li legge, che è l'unico motivo per cui chiunque altro li prende sul serio.

## Cosa l'agente deve mostrare

I controlli sono lo scheletro. Ciò che li fa funzionare è una proprietà che l'industria chiama osservabilità, e che un direttore di stabilimento chiamerebbe poter vedere il funzionamento.

Tre cose devono essere visibili per ogni decisione, e il blocco della Vetreria Bosco ha fallito su tutte e tre allo stesso modo.

Le fonti: quale strumento, quale registro, quale documento, con un timestamp e un identificatore. Il registro dell'agente diceva *GD-3, ultime 400 letture*, che era vero e insufficiente, perché non diceva che la costante di calibrazione collegata a GD-3 era un registro con una data, e che la data era più vecchia del certificato nell'ufficio qualità.

La confidenza: 0,91, che sembrava un numero forte ed era un'affermazione sulla diffusione delle ultime quattrocento letture. Non era un'affermazione sul fatto che lo strumento stesse dicendo la verità, e l'agente non aveva vocabolario per quella distinzione, perché nessuno glielo aveva dato. Una confidenza che non dice di cosa è fiduciosa è un numero che si lusinga da solo.

Le alternative: cos'altro si sarebbe potuto fare. Riesaminare con il calibro di riferimento. Chiedere al laboratorio. Aspettare un'ora. L'agente non ne ha considerata nessuna, perché nessuna era uno strumento che avesse.

Questo ultimo punto è dove un protocollo che la maggior parte degli stabilimenti non ha mai sentito diventa uno strumento di governance. Il Model Context Protocol, pubblicato nel novembre 2024, è un modo per dichiarare ciò che un agente può toccare: ogni capacità è un server con un nome, uno scopo e una credenziale, e l'agente può chiamare solo ciò che gli è stato dato. Alla Vetreria Bosco lo storico è esposto in sola lettura, il sistema di etichettatura è esposto con un permesso di blocco, e i registri di calibrazione sono un terzo server che l'agente non aveva fino a giugno, motivo per cui non ha guardato. Il confine non è nel prompt e non in un documento di policy. È nell'elenco dei server, che una persona può leggere, e che dice in linguaggio semplice ciò che l'agente è in grado di fare e, per omissione, ciò che non è in grado di fare.

Il protocollo non rende un agente sicuro. Rende la domanda ponibile. Uno stabilimento che non può elencare gli strumenti che il suo agente può chiamare non può rispondere all'unica domanda che un regolatore, un revisore o un capo turno spaventato farà, che è: cosa può farci?

L'ultimo strumento è il red team. Una volta al trimestre, due persone che non hanno costruito il sistema trascorrono una giornata cercando di farlo sbagliare: un certificato falso, un registro obsoleto, un'email plausibile, un sensore che riporta un numero internamente coerente ed esternamente falso. L'esercizio alla Vetreria Bosco in settembre ha prodotto quattro risultati, tre dei quali minori, e uno che contava: l'agente avrebbe accettato un certificato di calibrazione da qualsiasi mittente, perché il certificato era un documento e il documento era un fatto. Ora ne accetta uno da due indirizzi nominati e controlla il certificato contro il registro del laboratorio.

## L'obiezione

L'obiezione non è che l'agente avesse torto. È che la risposta all'errore è stata aggiungere sei regole, un pulsante, una riunione mensile, un protocollo e un red team, e che un sistema che ha bisogno di tutto questo è un sistema che è diventato più lento della cosa che ha sostituito.

C'è una versione di questa obiezione che è corretta, ed è la versione in cui i controlli sono applicati a tutto. Un blocco che richiede due strumenti, una seconda chiave, un canale di dissenso e una revisione è un blocco che richiede un'ora, e se ogni decisione in uno stabilimento richiedesse un'ora lo stabilimento si fermerebbe. La risposta è che i controlli non sono uniformi. Sono graduati dal prezzo dell'essere sbagliati, che è lo stesso principio dell'involucro e lo stesso principio della scala dell'autonomia. Una regolazione del tasso di trazione del quattro percento per nove minuti richiede un registro e nient'altro. Un blocco su un lotto cliente richiede un secondo strumento e un nome. Una decisione di fermare il forno richiede tre persone e una firma.

La seconda versione dell'obiezione è quella onesta, e viene da Gatti, nel corridoio, dopo la revisione. "Quindi dovrei fidarmi di nuovo di esso."

Non deve, e il capitolo sarebbe disonesto se fingesse il contrario. La fiducia non è il meccanismo, e uno stabilimento che funziona sulla fiducia in un sistema ha semplicemente spostato il problema. Il meccanismo è che l'errore è delimitato, visibile e reversibile: delimitato da un involucro che dice ciò che l'agente non può fare, visibile in un registro che una persona può leggere in un minuto, reversibile da un pulsante rosso che è stato premuto in un'esercitazione. Lo stabilimento non ha deciso di fidarsi dell'agente. Ha deciso che un sistema che può sbagliare in un modo visibile, registrato e correggibile entro un'ora è una scommessa migliore di un sistema i cui errori sono distribuiti tra le abitudini e mai scritti.

C'è un'ultima cosa da dire, ed è la cosa che la revisione ha detto sottovoce e non ha messo nei verbali. Nei tre anni prima dell'agente, lo stabilimento aveva avuto due spedizioni sbagliate causate dallo stesso calibro e dallo stesso giudizio umano: un lotto rilasciato che avrebbe dovuto essere bloccato, trovato dal cliente, accreditato. Nessuno di essi ha prodotto una riunione, perché nessuno di essi era colpa di nessuno in particolare, e un fallimento che appartiene a tutti è un fallimento che non appartiene a nessuno. L'errore dell'agente ha prodotto una revisione di due ore, cinque controlli e un red team. Questo non è un motivo per sbagliare. È un motivo per preferire un errore che lascia un documento.

Ferrero ha tenuto l'agente. Lo ha tenuto con condizioni, e ha detto la frase che ho sentito da ogni direttore di stabilimento che ha preso questa decisione e mai da uno che non l'ha presa: "Se lo spegniamo, torniamo ad avere ragione per caso."

Avere torto ha un prezzo. Così come essere lenti, e il prezzo di essere lenti viene pagato ogni giorno, in piccole quantità, da persone che non vedono mai la fattura. Il prossimo capitolo mette entrambi sullo stesso foglio di calcolo e cerca di sommarli.
