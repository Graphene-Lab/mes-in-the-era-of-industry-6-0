# Capitolo 28 --- L'aritmetica dell'imprevisto

Renata Sala è stata la controller di Vetreria Bosco per nove anni, e ha un foglio di calcolo con quattro numeri, e lo mette sul proiettore alle otto e mezza di un giovedì di novembre con l'espressione di una donna a cui è stato chiesto di fare qualcosa che considera leggermente indecente.

La sala è la sala riunioni accanto all'ufficio vendite, con un tavolo troppo lungo per essa e una finestra che dà sul parcheggio. Aldo Bosco è a capo del tavolo perché possiede l'azienda. Chiara Ferrero è di fronte a lui. Io sono in fondo, con un taccuino, che è dove ho passato la maggior parte di questo libro.

I quattro numeri sono quelli che lo stabilimento usa per descrivere una giornata negativa, e Sala li ha presi dai conti piuttosto che da una brochure, che è il motivo per cui vale la pena scriverli.

Un'ora di fermo del cold end costa 840 euro, perché la linea produce 2.000 bicchieri all'ora e ciascuno porta circa 0,42 euro di contributo. Un ordine in ritardo costa circa 12.000 euro in crediti, che è il numero che il cliente del quattordici maggio ha negoziato e che il direttore vendite ha ora inserito in ogni contratto. Un lotto bloccato, nello stabilimento farmaceutico vicino a Latina che questo libro ha visitato in un capitolo precedente, costa 9.000 euro all'ora di occupazione, che è il reattore, le utenze, il laboratorio e la programmazione che sposta. Un richiamo di un lotto di acqua in bottiglia costa circa 46.000 euro, e lo stesso richiamo scoperto tardi costa dieci volte tanto, e le dieci volte non sono il denaro.

"Questi sono i quattro," dice Sala. "Fermatezza, ritardo, blocco, richiamo. Ogni stabilimento in cui ho mai lavorato ha quei quattro numeri da qualche parte, e nessuno di essi è nel budget come voce, perché non sono costi. Sono l'assenza di ricavi, che è una cosa diversa e molto più facile da ignorare."

Bosco fa la domanda che fa sempre. "E il quinto?"

"Il quinto è quello che non abbiamo," dice lei. "Il costo di una decisione che arriva quattro ore in ritardo."

## Il quinto numero

Il quinto numero non è un costo. È un tasso, e ha un'unità che nessuno stabilimento in Italia misura attualmente: euro al minuto di latenza decisionale.

La definizione è ristretta apposta. La latenza decisionale è l'intervallo tra il momento in cui lo stabilimento avrebbe potuto sapere qualcosa e il momento in cui lo stabilimento ha agito di conseguenza. Non il momento in cui lo ha scoperto, che di solito è lo stesso del momento in cui avrebbe potuto saperlo, e non il momento in cui qualcuno ha scritto un rapporto al riguardo, che di solito è molto più tardi e non vale nulla. L'intervallo tra sapere e fare.

Ogni stabilimento misura ossessivamente la prima metà di quell'intervallo. Lo storico marca un sensore al millisecondo, il MES registra lo scarto al secondo, l'allarme arriva con quattro decimali. La seconda metà non è misurata da nessuno, ed è la metà che costa, perché la prima metà è una proprietà dello strumento e la seconda metà è una proprietà dell'organizzazione.

A Vetreria Bosco, prima dell'agente, la seconda metà era di circa tre ore e quaranta minuti, come mediana, sugli eventi di un anno. Non era colpa di nessuno e non era uno scandalo. Era il tempo che ci voleva perché un numero su uno schermo diventasse una frase in una stanza con una persona dentro che aveva l'autorità di agire: il capoturno che nota, il capoturno che decide se chiamare il direttore dello stabilimento, il direttore dello stabilimento che è in riunione, il tecnico di manutenzione che dorme a Nembro.

Dopo l'agente, la mediana è di quattro minuti, e quei quattro minuti sono quasi tutti spesi a lavorare piuttosto che a decidere: il tasso di trazione si muove al quarto secondo e l'effetto è confermato al quarto minuto.

Questo è l'intero cambiamento, espresso come un numero, ed è il numero di cui tratta questo capitolo.

Le tre ore e quaranta minuti non sono state misurate da nessuno finché Sala non le ha misurate, in ottobre, con un foglio di calcolo e un cattivo umore. Il metodo era grossolano e chiunque può copiarlo. Ha preso gli ultimi venti disagi dell'anno dal registro degli incidenti, e per ciascuno ha trovato due timestamp: il primo momento in cui esistevano i dati che avrebbero giustificato l'azione, che di solito è lo storico, e il momento in cui lo stabilimento ha effettivamente agito, che di solito è un ordine di lavoro, un registro telefonico o un arresto della linea. La differenza, venti volte, è la distribuzione.

La mediana è risultata di tre ore e quaranta minuti. Il novantacinquesimo percentile è risultato di undici ore, e le undici ore erano tutte dello stesso tipo di evento: qualcosa che iniziava nel turno di notte e su cui agiva il turno diurno. Questo è il numero che avrebbe dovuto spaventare lo stabilimento, e non lo fece, perché non era mai esistito. Uno stabilimento che conosce la sua latenza mediana crede di essere reattivo. Uno stabilimento che vede la sua coda sa che una notte su venti, la decisione arriva dopo che il turno che avrebbe potuto prenderla è andato a casa.

La metrica ha una virtù che conta più della sua precisione: è l'unico numero in questo libro che uno stabilimento può calcolare il giorno in cui decide di iniziare, senza comprare nulla, e sarà sbagliato in una direzione interessante. Ogni stabilimento che ha fatto l'esercizio ha scoperto che la sua latenza è più lunga di quanto i manager credevano e più corta di quanto gli operatori temevano, e che il disaccordo tra queste due convinzioni è di per sé una scoperta.

## La scala

La domanda successiva ovvia è quanto costa un minuto di latenza, e la risposta ovvia --- che è una costante --- è sbagliata, e lo sbaglio è la cosa più utile del capitolo.

Prendete la notte del dodici maggio, che questo libro ha già descritto, quando il termocoppia nella zona quattro è salito di 6,2 gradi in diciotto minuti. Tre versioni dello stesso evento, a tre latenze, costano tre importi molto diversi.

A quattro minuti, lo stabilimento rallenta il tasso di trazione del quattro percento per nove minuti, blocca, e perde 300 bicchieri di produzione, che sono 126 euro. L'opzione che è stata usata era disponibile perché qualcuno ha deciso presto.

A tre ore e mezza, che era la mediana storica, la deriva è arrivata a più undici gradi, i bicchieri che escono dal lehr hanno una deriva dimensionale che il misuratore del cold end cattura a lotti, e circa 4.000 bicchieri vanno al mucchio di rottame a 0,42 euro, che sono 1.680 euro. Questo è il numero che lo stabilimento usava per pagare, quattro o cinque volte all'anno, e non è mai apparso da nessuna parte come voce.

A undici giorni, il forno deve essere fermato. Una ricostruzione costa 2,4 milioni di euro e undici giorni di produzione persa, e il secondo numero è il più grande, perché undici giorni a 2.000 bicchieri all'ora sono altri 221.760 euro di contributo che non esistono.

Tre punti, e il costo al minuto di latenza in ciascuno di essi è di 31, 8 e 151 euro. Quello di mezzo è più economico al minuto del primo, che è il tipo di fatto che fa posare la penna a una controller, e non è un errore. È la forma della cosa.

Il costo della latenza non è una curva. È una scala, e i gradini sono i punti in cui la perdita cambia tipo. Sul primo gradino, si perde velocità: una linea che funziona al 96 percento invece del 100. Sul secondo, si perde prodotto: vetro che torna al mucchio di rottame. Sul terzo, si perde l'asset: un forno che deve essere ricostruito, un contratto che deve essere rinegoziato, un cliente a cui deve essere detto.

Tra i gradini, il tempo è a buon mercato. Al gradino, è catastrofico, e la catastrofe non è proporzionale al ritardo, perché ciò che cambia al gradino non è la quantità della perdita ma la sua categoria. Uno stabilimento può perdere velocità tutto il giorno. Non può perdere un forno.

Ecco perché la domanda utile non è "quanto costa un minuto" ma "quanto sono lontano dal prossimo gradino". Un capoturno con quattro ore di latenza su una deriva che ha una soluzione di nove minuti disponibile non è in pericolo. Lo stesso capoturno con quattro ore di latenza su un cuscinetto che gira caldo da martedì è a un turno da un gradino, e la differenza tra queste due situazioni è invisibile in ogni dashboard che l'industria abbia mai costruito, perché il dashboard mostra il valore e non la distanza dal bordo.

L'agente vive nella parte piatta della scala, ed è questo il punto. Non rende i gradini più piccoli. Li fa arrivare meno spesso, perché una decisione presa a quattro minuti è una decisione presa prima che la perdita abbia cambiato tipo.

## La legge di Little come denaro

Il secondo posto in cui la latenza si trasforma in denaro è quello in cui i contabili già credono, e vale la pena prenderlo sul serio perché è l'unica parte di questo argomento contro cui una banca presterà denaro.

Nel 1961, John Little, allora al Case Institute of Technology di Cleveland, dimostrò una relazione che era stata usata informalmente per decenni: il numero medio di elementi in un sistema è uguale al tasso con cui arrivano moltiplicato per il tempo medio che vi trascorrono. In una fabbrica, questo è WIP uguale a throughput per tempo di ciclo, ed è vero per qualsiasi coda, da un supermercato a un reattore.

La relazione è banale e le sue conseguenze non lo sono. Se lo stabilimento non può promettere una data di cui si fida, compensa con l'inventario: prodotti finiti tenuti in modo che un cliente possa essere servito dalle scorte piuttosto che dal programma. A Vetreria Bosco, le scorte di prodotti finiti erano di nove giorni di vendite, e la nota di Sala sul file diceva, nella prosa piatta di una controller, *tenute per coprire l'incertezza della pianificazione*. Nove giorni di un fatturato di 10,4 milioni di euro sono 256.000 euro di scorte, a costo, sedute in un magazzino, e circa tre di quei nove giorni esistono perché lo stabilimento non si fida delle proprie date.

Allo stabilimento farmaceutico, la stessa legge opera su un articolo molto più costoso. Un lotto di 2.400 chilogrammi del valore di 380.000 euro rimane in quarantena mentre il registro di lotto viene revisionato e rilasciato, e la revisione richiede giorni perché il registro è assemblato a mano da quattro sistemi. Quaranta lotti all'anno, quattordici giorni in quarantena, sono una media di circa 580.000 euro di materiale in attesa di una firma, e la firma è in attesa di un documento, e il documento è in attesa di una persona che è in attesa di una riunione.

Accorciare la revisione da quattordici giorni a quattro, e lo stabilimento non diventa più redditizio in alcun modo che si veda nel conto economico. Diventa meno affamato di liquidità, che è la stessa cosa vista da una sedia diversa.

L'argomento del capitale circolante è reale ed è modesto, e vale la pena dichiararlo modestamente, perché è l'argomento che viene creduto da persone che non credono agli altri. A Vetreria Bosco il rilascio di tre giorni di scorte è 85.000 euro a costo e circa 5.100 euro all'anno al costo del capitale dello stabilimento. Allo stabilimento farmaceutico sono 35.000 euro all'anno. Nessuno di quei numeri cambierà un'azienda. Insieme al resto, cambiano il segno di un foglio di calcolo.

## La coda

Ora la parte dell'aritmetica che conta, e la parte che una controller non metterà su una slide senza essere sollecitata due volte.

L'anno medio a Vetreria Bosco va bene. Lo stabilimento produce vetro, spedisce la maggior parte in tempo, perde qualche percento in scarti, paga le sue penali, e finisce l'anno con un numero che il proprietario può accettare. Se modelli la media, l'agente è un investimento modesto con un rendimento modesto, e un consiglio attento lo metterebbe nel mucchio contrassegnato *più tardi*.

La media non è dove sono i soldi. I soldi sono nella coda, e la coda ha una proprietà che la rende invisibile alla contabilità: è rara, è grande, e non è nel budget, perché un budget è un piano per un anno che non è ancora accaduto e la coda è l'anno che va storto.

L'undici marzo 2011, alle 14:46 del pomeriggio, un terremoto di magnitudo 9.0 colpì al largo della costa di Tōhoku, e lo tsunami che seguì rimosse interi distretti industriali dalla mappa. Toyota fermò la produzione in Giappone. Così fecero tutti gli altri. La parte interessante è cosa accadde dopo.

Toyota sapeva, entro pochi giorni, quali delle sue parti provenivano da quale fornitore, e quali di quei fornitori erano stati colpiti, e quale stabilimento avrebbe potuto produrre la parte invece. Aveva costruito quella mappa dopo un incendio nel 1997 in uno stabilimento di un fornitore che produceva una piccola molla a valvola, un incendio che aveva fermato le proprie linee di Toyota entro un giorno e le aveva insegnato quanto poco sapesse della propria catena. Altri produttori, con la stessa logica just-in-time e una mappa peggiore, impiegarono settimane per scoprire cosa mancava. La lezione che l'industria trasse dal 2011 non fu che il just-in-time era sbagliato. Fu che una catena che non puoi vedere è una catena che non puoi salvare.

È la stessa lezione della scala, in una valuta diversa. L'evento non è il costo. Il tempo tra l'evento e la decisione è il costo, e la coda è dove quel tempo è più lungo, perché la coda è l'evento per cui nessuno ha una procedura.

Il foglio di calcolo di Sala ha una riga per esso, in fondo, in un carattere di una dimensione più piccola.

Un evento del forno ogni undici anni a 2,4 milioni di euro sono 218.000 euro all'anno di perdita prevista, e non appare in nessun budget, perché lo stabilimento non ha una voce chiamata *perdita prevista* e non saprebbe cosa metterci. Un richiamo scoperto tardi, a dieci volte 46.000 euro, sono 460.000 euro, e lo stabilimento non ne ha mai avuto uno. Una penale delle dimensioni di quella pagata da Bertolini Impianti, 564.000 euro per tre settimane su una macchina da 9,4 milioni di euro, è un numero che un'azienda di quelle dimensioni sopravvive una volta.

Somma il caso triennale e si presenta così, in migliaia di euro, al netto di tutto.

| | Anno 1 | Anno 2 | Anno 3 |
|---|---|---|---|
| Caso conservativo, netto | −205 | +97 | +145 |
| Caso base, netto | −133 | +169 | +217 |
| Conservativo, cumulativo | −205 | −109 | +36 |
| Base, cumulativo | −133 | +35 | +252 |

Il caso conservativo assume che lo stabilimento catturi un quarto delle proprie perdite evitabili nel primo anno, e metà entro il terzo. Il caso base assume che catturi il quaranta percento e poi il sessantacinque. L'investimento è di 344.000 euro nel primo anno, per lo più la nuvola privata, lo strumento e lo studio, e 114.000 euro all'anno dopo. Il pool evitabile è di 480.000 euro all'anno, preso dal registro degli incidenti dello stabilimento stesso in tre anni, e non è una stima di un consulente: è ciò che lo stabilimento ha effettivamente speso per fermi, crediti, scarti in eccesso, spedizioni urgenti e straordinari di recupero.

Il caso conservativo si ripaga in circa trenta mesi e finisce tre anni con trentaseimila euro in attivo. Questo non è un motivo per fare nulla. È un motivo per dire di no, e un direttore di stabilimento che non può dirlo ad alta voce non ha capito i propri numeri.

Il caso base si ripaga in ventuno mesi e finisce tre anni con un quarto di milione in attivo, che è un buon investimento e non una trasformazione.

Il motivo per farlo è la riga che non è nella tabella, perché la tabella è una media e la riga è una coda. Se l'agente sposta un evento del forno da *undici giorni e 2,4 milioni di euro* a *nove minuti e 126 euro*, una volta ogni undici anni, il valore atteso di quella singola riga è di 218.000 euro all'anno, ed è più grande dell'intero caso conservativo. Se trasforma un richiamo tardivo in uno puntuale, ha pagato per tre anni del programma in un pomeriggio.

Non si compra questo per la media. Si compra per la notte brutta, e la notte brutta è precisamente la cosa che un budget non può contenere.

## L'obiezione

L'obiezione viene da Sala, ed è la migliore del libro, perché è mirata al metodo e non alla macchina.

"Questo è un documento di vendita. Hai scelto il pool, scelto il tasso di cattura, scelto i tre anni, e la risposta è risultata positiva. Posso far dire qualsiasi cosa allo stesso foglio di calcolo cambiando uno di quei tre numeri, e così può fare la prossima persona che entra qui con un prodotto."

Ha ragione, e la risposta non è che i suoi numeri sono sbagliati. La risposta è da dove devono venire i numeri.

Il pool non è una stima. È il registro degli incidenti dello stabilimento stesso, all'indietro, per tre anni: ogni fermo con una durata, ogni nota di accredito con un cliente, ogni ora di straordinario di recupero, ogni camion spedito d'urgenza. Se il modello non riproduce quei tre anni quando viene eseguito su di essi, il modello è sbagliato e il programma non inizia. Questo è il primo test, ed è un test che lo stabilimento può eseguire prima di comprare qualsiasi cosa, con un foglio di calcolo e due persone e una settimana.

Il tasso di cattura non è scelto nemmeno. Viene misurato, in modalità ombra, prima che venga trasferita qualsiasi autorità, che è l'argomento del prossimo capitolo. Lo stabilimento esegue l'agente per tre settimane con un essere umano che agisce su ogni decisione, e conta quante volte la decisione dell'agente sarebbe stata migliore, peggiore o uguale. Quel conteggio, e non un'ipotesi, è il tasso di cattura, e se risulta al dieci percento il programma è più piccolo di quanto dice la tabella.

Il terzo numero, l'orizzonte, è una scelta, ed è l'unica. Tre anni è scelto perché la nuvola privata e lo strumento hanno una vita più lunga di quella e lo stabilimento intende tenerli, e perché un caso di cinque anni lusingherebbe la risposta e un caso di un anno renderebbe qualsiasi cambiamento impossibile. Uno stabilimento che vuole un caso di un anno non dovrebbe farlo, e dovrebbe dirlo, e dovrebbe spendere i soldi in un secondo forno invece.

L'obiezione sotto l'obiezione è quella che conta, e non riguarda l'aritmetica. È che un direttore di stabilimento che mette un numero sulla coda ha accettato di essere giudicato dalla coda, e la coda è l'unica cosa che non può controllare. Se il forno non si rompe nei prossimi tre anni, l'agente sembrerà un modo costoso per risparmiare 126 euro nove volte, e la persona che lo ha approvato dovrà difenderlo in una riunione dove qualcuno dirà, con la sicurezza di una persona che non è mai stata in fabbrica alle tre del mattino, che non è successo nulla.

La risposta onesta a questo è quella che Ferrero ha dato nella riunione, e non è un numero. "Abbiamo comprato assicurazioni per undici anni chiamandole manutenzione. La differenza è che questa ci dice cosa ha fatto."

C'è un altro limite, e appartiene a un capitolo sull'aritmetica. Il modello non può prezzare la cosa di cui la maggior parte di questo libro ha parlato, che è la differenza tra uno stabilimento che sa e uno stabilimento che agisce, e l'effetto di quella differenza sulle persone in esso. Un capoturno che viene svegliato due volte al mese invece di due volte a notte non è una riga in un foglio di calcolo. Un responsabile qualità che può rispondere a una domanda in quaranta secondi invece che in un giorno non lo è nemmeno. La controller lo sa, e lo ha detto nella riunione a modo suo, e poi è tornata al foglio di calcolo, perché qualcuno deve farlo.

L'aritmetica giustifica il cambiamento. Non lo spiega, e uno stabilimento che compra basandosi solo sull'aritmetica rimarrà deluso dal secondo anno, quando le perdite facili sono finite e ciò che rimane è un sistema che deve essere alimentato, controllato e discusso. Il metodo è ciò che fa funzionare il secondo anno, e il metodo è una sequenza di piccoli trasferimenti di autorità, ciascuno guadagnato, e ci vogliono novanta giorni per fare il primo.
