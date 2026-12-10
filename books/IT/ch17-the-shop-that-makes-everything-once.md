# Capitolo 17 --- L'officina che fa tutto una volta sola

Il centro di lavoro a cinque assi di Officine Valli inizia a cantare alle 10:20 di un martedì mattina, e poi smette di cantare.

Un centro di lavoro a diciottomila giri al minuto ha un suono che gli uomini in officina possono sentire attraverso i loro protettori auricolari, un fischio alto e pulito che si alza sopra il rumore del refrigerante, dei compressori e delle altre quattro macchine. Gianni Boselli sta impostando questa macchina da undici anni, e conosce quel fischio come un autista conosce il suono del proprio motore. Alle 10:19 cambia: un tremolio, poi una ruvidità, poi uno stridio che dura circa un secondo e mezzo. Lui preme il tasto di arresto avanzamento prima che lo faccia la macchina, e l'utensile si ferma nel taglio, a metà di una tasca in un blocco d'acciaio.

L'allarme sullo schermo dice guasto all'orientamento del mandrino. Boselli apre lo sportello, e c'è un odore di isolante surriscaldato e grasso bruciato, che è l'odore di un cuscinetto che ha appena detto la verità. Il mandrino è il cuore di una macchina a cinque assi, e non è una parte che puoi cambiare come una punta da trapano. È un'unità che esce dalla testa su un pallet, torna da uno specialista, e torna a casa settimane dopo, oppure viene scambiata con un'unità revisionata se sei fortunato e il distributore ne ha una.

Paolo Valli è nell'ufficio sopra l'officina quando la macchina si ferma, e sa che si è fermata perché l'ufficio è più silenzioso. Possiede Officine Valli da ventidue anni, e l'officina è cinque macchine e undici persone e un magazzino utensili e un cortile con un muletto dentro, e produce pezzi per le macchine di altri: blocchi idraulici, inserti per stampi, staffe, carter, i pezzi d'acciaio che tengono altri pezzi d'acciaio. Ci sono quattordici lavori in coda questa mattina, e due di essi sono promessi per questa settimana.

Lui scende le scale due gradini alla volta, cosa che a cinquantasei anni non dovrebbe fare, e si ferma alla macchina con Boselli e guarda l'allarme.

"Cuscinetto?" dice.

"Cuscinetto," dice Boselli.

"Quanto tempo?"

"Due settimane se va a Milano. Cinque giorni se il distributore ha un'unità revisionata."

"E se non ce l'ha?"

"Allora due settimane."

Valli guarda la lavagna della coda a muro, che è una lavagna bianca con quattordici righe di strisce magnetiche, e lo schermo sulla scrivania accanto, che è il MES, e che conosce gli stessi quattordici lavori in modo diverso. La lavagna bianca dice ciò che gli uomini credono. Lo schermo dice ciò che il sistema crede. Questa mattina, per una volta, sono d'accordo: l'officina ha perso la sua unica macchina a cinque assi, e cinque dei quattordici lavori non possono essere fatti altrove.

## Quattordici lavori e cinque macchine

L'officina conto terzi è la forma più antica di produzione ancora competitiva, e la meno compresa dall'industria del software.

La logica è semplice. Qualcuno ha bisogno di quaranta pezzi di una cosa, o tre, o uno, e la cosa non è standard, e il volume non giustifica una linea dedicata, e la tolleranza è abbastanza stretta da non poter essere fatta da chiunque con un trapano e un buon occhio. Quindi il lavoro va a un'officina che possiede macchine a uso generale e persone qualificate, e l'officina lo fa, e poi fa qualcosa di completamente diverso, e poi fa qualcos'altro.

Questo è tutto il business, e tutto ciò che è difficile ne deriva. Quattordici lavori in coda significano quattordici percorsi diversi. Il lavoro 4509 va dalla sega alla fresa a tre assi al trapano alla rettificatrice al controllo qualità. Il lavoro 4512 va dalla sega al cinque assi, poi all'elettroerosione a filo, poi al controllo qualità. Il lavoro 4518 ha bisogno del cinque assi due volte, una per ogni faccia, con un cambio di attrezzatura in mezzo. Le stesse cinque macchine appaiono in quasi ogni percorso, in un ordine diverso, con un setup diverso, per un cliente diverso, a una tolleranza diversa.

La tassa su tutto questo è il setup. Cambiare una macchina da un lavoro a un altro significa cambiare l'attrezzatura, gli utensili, il programma e gli offset, e richiede tra i quaranta minuti e le tre ore a seconda di quanto i due lavori abbiano in comune. Un'officina che esegue quattordici lavori a settimana e imposta ogni macchina per ogni lavoro passa un terzo della sua vita a impostare. Un'officina che raggruppa i lavori per famiglia di attrezzatura --- tutti i lavori che tengono il pezzo nella stessa morsa, tutti i lavori che usano lo stesso tombstone --- spende meno. Il raggruppamento non è un dettaglio. È la differenza tra un'officina che guadagna e un'officina che è solo occupata.

La seconda difficoltà è che il lavoro in corso non è una linea. È uno spargimento. Ci sono cesti di pezzi sul pavimento, sugli scaffali, sul banco vicino alla rettificatrice, nella sala di controllo, su un pallet vicino alla porta in attesa del camion del cliente. Un pezzo può essere in uno qualsiasi di quei posti, e l'unica registrazione di dove si trova può essere un'etichetta scritta a mano, e l'etichetta può essere sbagliata. In uno stabilimento che produce un unico prodotto, il WIP è un numero. In un'officina conto terzi, il WIP è una geografia, e conoscere la geografia è gran parte dell'abilità del programmatore.

La terza difficoltà è quella che nessuno nota finché un cliente non chiama. Ogni lavoro porta un pacchetto: il disegno, il programma NC, il piano di controllo, il certificato del materiale. In un'officina con quattordici codici in coda, la revisione sbagliata sulla macchina non è un errore amministrativo; è un pezzo scartato e una conversazione. E poiché un cliente può chiedere, due anni dopo, quale colata d'acciaio è andata nei quaranta pezzi consegnati a marzo, l'officina deve rispondere a livello di lavoro, e spesso di numero di serie. La maggior parte delle officine conto terzi risponde a quella domanda da una cartella. La cartella funziona finché la persona che la teneva non va in pensione.

La quarta difficoltà è che il cliente non sta comprando un prodotto. Il cliente sta comprando una data. Un'officina che dice di sì a tutto e consegna in ritardo è un'officina che non avrà clienti tra tre anni, e un'officina che dice di no troppo spesso è un'officina che non avrà clienti tra uno. Il preventivo è il momento in cui la capacità dell'officina, la sua abilità e la sua onestà si incontrano, e di solito è fatto da una persona, al telefono, in quattro minuti, a memoria.

![Diagram](../../assets/diagrams/d17-job-routing.IT.svg)

Ecco perché il MES tradizionale lotta qui più che altrove. Il MES è stato progettato attorno all'idea che un prodotto abbia un percorso e che il percorso si ripeta. Un'officina conto terzi ha un percorso per lavoro, e il percorso cambia quando il cliente cambia una dimensione, e la stessa macchina si comporta diversamente su codici diversi perché il materiale è diverso e l'attrezzatura è diversa e l'uomo è diverso. Un OEE mediato su quattordici lavori non è una misurazione; è una voce.

## La coda

Entro le 10:24 l'officina sa tre cose.

La prima è che il mandrino andrà a Milano con il furgone del pomeriggio, e lo specialista chiamerà mercoledì con una diagnosi, e il caso migliore è un'unità revisionata in scambio in cinque giorni. La seconda è che i lavori 4512 e 4518 sono promessi rispettivamente per venerdì e giovedì, ed entrambi sembrano aver bisogno del cinque assi. La terza è che ci sono altri dodici lavori, e alcuni possono essere spostati e altri no, e nessuno in officina ha l'intera immagine in testa in una volta, incluso Valli, che fa questo da ventidue anni ed è onesto riguardo ai limiti della sua memoria.

Ciò che accade dopo accade sullo schermo nell'ufficio e sulla lavagna bianca, e poi sul pavimento, e poi al telefono, e ci vogliono circa venti minuti in totale.

L'agente prende i quattordici lavori e li ordina in base a ciò di cui hanno bisogno. Nove di essi possono essere fatti sulle macchine a tre assi, perché la loro tolleranza è abbastanza larga e la loro geometria è abbastanza semplice, e l'agente controlla ciascuno contro la capacità della macchina piuttosto che contro la descrizione del lavoro, che è la differenza tra una promessa e un'ipotesi. Cinque non possono: 4509, 4512, 4514, 4521 e 4523. Di questi cinque, due sono abbastanza piccoli per essere fatti all'esterno, presso un'officina partner a Vobarno che ha già fatto lavori per Valli, e un terzo, 4512, è promesso per venerdì e va con loro, perché il tre assi non può raggiungere la sua quinta faccia senza un setup che richiederebbe più tempo dell'attesa. Rimangono due lavori da aspettare per il mandrino, ed entrambi sono promessi per la settimana dopo la prossima.

Poi fa la parte che nessuna lavagna bianca può fare. Raggruppa i nove lavori re-indirizzati per attrezzatura, e scopre che sei setup li copriranno invece di undici, perché quattro dei lavori tengono il pezzo nella stessa morsa e altri due condividono un tombstone. Sei setup invece di undici sono cinque volte quaranta minuti, che sono tre ore e venti minuti di tempo macchina che l'officina non sapeva di avere.

Poi guarda i due lavori promessi. Il lavoro 4518, per un cliente a Bologna, è uno dei nove, ma ha bisogno di una modifica all'attrezzatura prima di poter funzionare sul tre assi, e l'agente mette quella modifica sul banco di Boselli per le undici e il lavoro sulla macchina per mercoledì mattina. Il lavoro 4512, per Franco Zani a Lumezzane, non può essere spostato: è un blocco idraulico con cinque facce e un alesaggio che deve essere vero a quattro centesimi. Quindi va a Vobarno con gli altri due piccoli lavori, sul furgone alle due, e torna venerdì mattina per il controllo.

Alle 10:26 l'agente chiama Zani. Dice cosa è nella prima frase --- il sistema dell'officina, che chiama per istruzione di Paolo, con Paolo nell'edificio --- perché la busta lo richiede, e perché un cliente a cui viene detto chi sta chiamando è un cliente che può decidere se preoccuparsi.

"Franco. Il cinque assi è fermo. Il mandrino."

"Quanto tempo?"

"Cinque giorni, forse due settimane. Il tuo blocco va a Vobarno questo pomeriggio. Torna venerdì mattina, e lo controllerò io stesso, e sarà al tuo cancello venerdì pomeriggio."

"Venerdì è venerdì, chiunque stia chiamando."

"Venerdì è venerdì," dice l'agente, "e se non lo è, lo saprai giovedì a mezzogiorno, non venerdì alle quattro."

C'è una pausa. Zani compra da questa officina da nove anni, e ha sentito promesse da essa prima, e le ha sentite mantenute e le ha sentite infrante.

"Mandami la conferma per iscritto," dice.

Alle 10:31 l'agente chiama Bologna, e la notizia lì è migliore, perché l'agente ha verificato che la modifica all'attrezzatura funzionerà, e il lavoro sarà sul tre assi entro mercoledì mattina e finito giovedì. Alle 10:41 fa un preventivo per il lavoro 4520, una richiesta urgente arrivata via email alle 9:50 per un cliente a Modena che vuole trenta pezzi in dieci giorni, e il preventivo che invia dice quattordici giorni, con una nota che spiega perché: il cinque assi è fermo fino all'otto, e il pezzo ha bisogno di due operazioni su di esso, e l'officina non prometterà una data che non può mantenere. Il cliente a Modena richiama alle 11:20 e accetta i quattordici giorni, perché una data reale vale più di una data anticipata.

## Cosa la coda avrebbe detto

Un MES tradizionale avrebbe segnato la macchina come ferma, e avrebbe avuto ragione.

Alle 10:21 il cinque assi sarebbe passato a uno stato chiamato *fermo*, e ogni lavoro instradato attraverso di esso sarebbe passato a uno stato chiamato *ritardato*, e la coda si sarebbe congelata nella forma che aveva alle 10:20. La lavagna avrebbe mostrato la cascata in rosso. I due lavori promessi sarebbero mostrati come a rischio, e gli altri dodici sarebbero mostrati come bloccati, e l'officina avrebbe avuto un'immagine perfetta di un problema e nessuna immagine di una soluzione.

Poi l'officina avrebbe aspettato Valli. Lui sarebbe sceso dalla macchina, avrebbe guardato lo schermo, e avrebbe iniziato a ripianificare a mano, il che significa con una matita e la lavagna bianca e un telefono, e gli avrebbe preso gran parte della giornata. Ci sarebbe arrivato. L'ha già fatto prima, ed è bravo, e l'officina è sopravvissuta ventidue anni grazie alla sua capacità di fare esattamente questo. Ma lo avrebbe fatto una volta, martedì, e il piano sarebbe stato un'istantanea, e mercoledì mattina l'istantanea sarebbe stata di nuovo sbagliata, perché la rettificatrice si sarebbe fermata o un cliente avrebbe spostato una data.

E i due lavori promessi probabilmente sarebbero partiti in ritardo. Non perché Valli non avrebbe potuto risolverlo, ma perché la soluzione richiedeva tre cose che non poteva fare contemporaneamente: controllare nove lavori contro la capacità delle macchine a tre assi, trovare il raggruppamento dei setup, e fare due telefonate prima che i clienti iniziassero a chiamarlo. Lui avrebbe fatto la prima, sarebbe rimasto senza tempo per la seconda, e avrebbe fatto le chiamate alle quattro del pomeriggio, che è quando un cliente ha già iniziato a preoccuparsi.

Ecco il log.

```
10:20:41  5-axis: spindle orientation fault; axis stopped; 14 jobs in queue
10:21:10  at risk: 4512 (Lumezzane, Friday), 4518 (Bologna, Thursday)
10:21:52  action: 9 jobs re-routed to 3-axis after capability check
10:22:30  action: setups grouped by fixture; 6 setups instead of 11
10:23:15  outsource: 4512, 4509, 4514 to Vobarno; van at 14:00
10:26:40  call Zani, 3 min 10 s; Friday held; Bologna called at 10:31
10:41:02  quote 4520: 14 days, not 10; reason stated; accepted 11:20
```

Sette righe. Quelle interessanti sono la seconda e l'ultima. La seconda è l'elenco di ciò che è a rischio, che è l'unica parte del log che un cliente vedrebbe mai, e l'ultima è un rifiuto, che è la cosa più difficile per un sistema da scrivere e la cosa più preziosa che può produrre.

L'obiezione viene da Valli stesso, e la solleva prima di firmare qualsiasi cosa. Un sistema che re-indirizza il lavoro, raggruppa i setup, invia i suoi lavori a un partner e fa preventivi ai suoi clienti a suo nome è un sistema che sta gestendo la sua officina. Cosa resta per lui?

Cosa resta è la parte che lui effettivamente fa. Decide, nei primi cinque minuti, che il mandrino va a Milano e non al distributore, perché Milano è più economica e può vivere con cinque giorni. Decide che Vobarno è accettabile per 4512, perché conosce Contini da quindici anni e sa cosa torna da quell'officina. Decide che il preventivo di quattordici giorni è la risposta giusta per Modena, perché conosce il cliente e sa che un secondo ritardo gli costerebbe il conto. L'agente fa l'aritmetica e fa le chiamate; Valli fa i tre giudizi che l'aritmetica non può fare, e li fa nel tempo che ci vuole per scendere le scale.

La distinzione è quella a cui questo libro continua a tornare. Il sistema non sa quanto vale un cliente, o quale partner è affidabile, o quando una data vale più di uno sconto. Conosce la coda, la capacità delle macchine, le famiglie di setup e le promesse che sono state fatte. È un bel po', e non è giudizio. È la materia prima del giudizio, consegnata in venti minuti invece che in un giorno.

## L'aritmetica di un mandrino

Un guasto al mandrino è un piccolo evento con un conto grande, e il conto ha tre righe.

La prima riga è la macchina. Un centro di lavoro a cinque assi guadagna circa 180 euro all'ora di contributo quando sta tagliando, e non taglierà per sei giorni lavorativi, che sono circa novantasei ore su due turni, e questo sono 17.280 euro. La maggior parte di questo non è perso, perché la maggior parte del lavoro si sposta sulle altre macchine, e le altre macchine non erano piene. Ma una parte è persa, e la parte che è persa è quella che solo questa macchina poteva fare.

La seconda riga è il re-indirizzamento. Nove lavori sulle macchine a tre assi, raggruppati in sei setup invece di undici, costano 1.900 euro in più in tempo di setup e lavoro di attrezzatura rispetto al piano originale. Quei 1.900 euro riacquistano i due lavori promessi, che altrimenti sarebbero stati in ritardo, e due lavori in ritardo a Officine Valli costano circa 12.000 euro in penali e spedizioni accelerate, che è ciò che i clienti addebitano quando una linea si ferma perché un blocco d'acciaio non è lì. L'officina risparmia anche i 9.600 euro che avrebbe speso in trasporto aereo e straordinari per recuperare le date, quindi il netto del re-indirizzamento è un guadagno di circa 7.700 euro, prima che qualcuno conti i clienti che non se ne sono andati.

La terza riga è l'esternalizzazione. I tre lavori che sono andati a Vobarno costano 2.400 euro in più rispetto a farli in casa, e uno di essi è un ordine da 34.000 euro da un cliente che è con l'officina da nove anni. Pagare 2.400 euro per proteggere un ordine da 34.000 euro non è una decisione che richiede una riunione. È una decisione che richiede qualcuno che la prenda prima delle due, perché il furgone parte alle due.

Somma le tre righe e l'evento costa all'officina poche migliaia di euro nette, contro una perdita che sarebbe stata a cinque cifre e due clienti. Questa è l'aritmetica di un'officina conto terzi in un martedì negativo, ed è il motivo per cui il proprietario ha una lavagna bianca: i numeri sono abbastanza piccoli da essere fatti a mano e abbastanza grandi da contare, e l'unica risorsa scarsa è l'ora in cui devono essere fatti.

## Una valle di piccole imprese

L'officina conto terzi non è un relitto. È la forma organizzativa che ha reso ricca una parte d'Italia, e la migliore descrizione è stata scritta da due studiosi americani che sono venuti a guardare l'Emilia-Romagna e sono tornati a casa con una teoria.

Nel 1984 Michael Piore e Charles Sabel pubblicarono *The Second Industrial Divide*, e l'argomento era che il futuro della produzione non era necessariamente il grande impianto integrato che Ford e Sloan avevano costruito. C'era un altro modello, visibile nelle città tra Bologna e Rimini, dove una macchina per imballaggio non era fatta da un'azienda ma da quaranta: un'azienda che la progettava, un'azienda che fuseva i telai, un'azienda che faceva i riduttori, un'azienda che faceva la lamiera, un'azienda che cablava i quadri, un'azienda che rettificava gli alberi, e una rete di relazioni abbastanza fitta che un progettista poteva portare un disegno in città e avere un prototipo in una settimana. Lo chiamarono specializzazione flessibile, e la frase non era un complimento alla piccolezza. Era un'osservazione sul coordinamento: molte piccole imprese, ciascuna con una competenza ristretta, coordinate dal mercato e dall'abitudine piuttosto che dalla gerarchia, possono essere più veloci e più adattabili di una grande impresa che possiede tutto.

La valle dell'imballaggio intorno a Bologna è la prova, ed è per questo che un'azienda come Bertolini può costruire una macchina in novanta giorni, ed è per questo che un'officina come Officine Valli può esistere: perché c'è sempre qualcuno entro trenta chilometri che può rettificare un albero, fondere un telaio, cablare un armadio, o prendere tre lavori di venerdì quando il tuo mandrino muore. La densità è l'asset. Un'officina conto terzi in un posto senza altre officine conto terzi è un'officina conto terzi senza opzioni.

La stessa densità è il motivo per cui il software deve essere diverso. In uno stabilimento che possiede tutto, un programma è un documento interno. In un distretto, un programma è un insieme di promesse ad altre imprese, e le promesse sono fatte da persone che si conoscono da vent'anni e che si ricorderanno, a marzo, se hai chiamato martedì. Quando l'agente ha chiamato Vobarno alle 10:23 e ha chiesto se Contini poteva prendere tre lavori, stava facendo ciò che Valli avrebbe fatto, con la stessa voce, alla stessa ora, e la risposta è tornata in quattro minuti perché la relazione era già lì. Il software non ha creato la relazione. L'ha resa utilizzabile alla velocità con cui è arrivata la crisi.

Alle quattro il furgone scende dalla collina con tre lavori a bordo, e Boselli inizia la modifica dell'attrezzatura per Bologna, e Valli sta alla lavagna bianca con un pennarello in mano e non scrive nulla, perché la lavagna è già giusta. Il cinque assi sta sotto un foglio di plastica con la testa aperta, in attesa di un pallet che arriverà giovedì.

Un'officina conto terzi fa ciò che il cliente chiede, uno alla volta, su macchine prenotate, per persone che ne hanno bisogno venerdì. Una linea configure-to-order fa una cosa in mille varianti, su una linea che funziona tutto il giorno, per tre clienti che ognuno vuole la propria versione e non accetterà quella di nessun altro.

Elmec, a Treviso, ha oggi 312 unità di un controllore di potenza sulla linea, in quattro varianti, e un lotto di connettori con la codifica sbagliata è appena arrivato all'estremità del kit.
