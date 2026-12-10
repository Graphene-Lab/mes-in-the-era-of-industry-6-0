# Capitolo 18 --- La Configurazione che si Spedisce da Sola

La linea all'Elmec è già in funzione alle 6:55 di un mercoledì mattina, e le prime quattro unità su di essa non sono lo stesso prodotto.

Sembrano uguali dalla porta. Un controller di potenza è una scatola grigia grande come una scatola da scarpe con un morsettiera a un'estremità e una ventola all'altra, e a sei metri nessuno potrebbe distinguerle l'una dall'altra. Da vicino sono quattro cose diverse. L'unità uno ha un modulo a 48 volt e un connettore codificato per il cablaggio di un cliente tedesco. L'unità due è la stessa scheda con un modulo a 24 volt e una codifica diversa, per un costruttore di macchine a Vicenza. L'unità tre ha l'involucro stampato per un'applicazione ferroviaria, motivo per cui richiede più tempo per essere costruito e motivo per cui non può essere aperto. L'unità quattro è una variante introdotta a marzo e che sarà ritirata a settembre, perché il prodotto del cliente in cui viene inserita ha un ciclo di vita di diciotto mesi e questa è la seconda metà.

Nadia Corrà gestisce le operazioni all'Elmec, e a quest'ora è in piedi all'estremità del kit con una stampa della sequenza del giorno e una tazza di caffè che non finirà. La sequenza è il documento più importante sulla linea, più importante di qualsiasi istruzione di lavoro, perché la linea è a modello misto e l'ordine delle unità determina se scorre o inciampa. L'unità ferroviaria richiede quaranta secondi in più rispetto a quella tedesca. Richiede anche una diversa attrezzatura di test, e il cambio dell'attrezzatura richiede novanta secondi. Se tre unità ferroviarie arrivano di seguito, la linea rimane a secco alla stazione di test e il buffer si riempie all'inizio. Se sono distanziate, i novanta secondi vengono assorbiti dalle unità circostanti e nessuno se ne accorge.

La sequenza della settimana è di 312 unità, quattro varianti, tre clienti; la fetta di oggi è di 104, ed è stata costruita dall'agente alle 5:40 dal libro ordini e dalle scorte di componenti. Corrà la controlla rispetto al piano di attrezzature a parete, la trova corretta e firma in cima alla stampa con una penna, che è un rituale che mantiene perché il supervisore di linea vuole vedere una firma su carta anche se la sequenza è sullo schermo.

Alle 14:12, l'unità SN-8842 fallisce il test finale, ed Elisa Marchetti, che gestisce la stazione di test da quattro anni, impiega circa nove secondi per capire perché.

## Un Prodotto, Quattro Prodotti

L'assemble-to-order è la forma di produzione che l'industria elettronica ha inventato e poi esportato a tutto il resto, e la sua logica vale la pena di essere esposta chiaramente perché è la logica della maggior parte dei beni in una casa moderna.

L'azienda non costruisce in base a una previsione di prodotti finiti, perché un controller finito per un cliente tedesco è inutile per un cliente ferroviario. Costruisce moduli a stock e assembla l'unità finita quando arriva l'ordine, da una configurazione che il cliente ha scelto. La configurazione è un elenco breve: tensione, codifica del connettore, involucro, rivestimento, versione del firmware, etichetta. Quattro varianti nel libro corrente, e il numero potrebbe essere quaranta se il reparto commerciale avesse la sua strada, e il motivo per cui è quattro è che ogni variante costa qualcosa in setup, in attrezzature di test, in formazione e nel rischio che un'unità riceva quella sbagliata.

La configurazione vive nell'ERP, come un insieme di opzioni collegate a una riga d'ordine. La linea non legge l'ERP. La linea legge un'istruzione di lavoro, e l'istruzione di lavoro deve essere la configurazione tradotta in ciò che una persona fa con le mani: questo connettore, questa coppia di serraggio, questo firmware, questo test, questa etichetta. La traduzione è dove gli stabilimenti configure-to-order vivono o muoiono. Se l'istruzione dice codifica A e il contenitore contiene codifica B, l'unità sarà costruita correttamente secondo la specifica sbagliata, e supererà ogni test che non controlla la codifica, e fallirà al cablaggio del cliente, sei settimane dopo, in un modo che costa un richiamo.

![Diagram](../../assets/diagrams/d18-variant-config.IT.svg)

La seconda cosa che rende questa forma di produzione diversa è la genealogia. In una vetreria, la tracciabilità a livello di lotto è sufficiente. In un controller, l'auditor del cliente chiederà quale modulo di potenza è andato nel numero di serie 8842, e la risposta deve essere un numero di serie, non un lotto, perché i moduli sono serializzati dal fornitore e il richiamo del fornitore, quando arriva, è specificato in numeri di serie. Quindi ogni unità porta un registro: il numero di serie della scheda, il numero di serie del modulo, il lotto del connettore, la versione del firmware, i risultati del test, l'operatore, la data. Quel registro è la memoria del prodotto, ed è l'unica cosa che si frappone tra un componente difettoso e un richiamo di tutto.

La terza cosa è il cambiamento. Il prodotto vive diciotto mesi. In quel tempo la scheda passa attraverso tre revisioni, il firmware attraverso cinque, il connettore attraverso due, e il cliente cambia un'etichetta due volte. Ogni cambiamento è un ECN, e ogni ECN ha un'effettività: da questo numero di serie in poi, o da questa data, o quando le vecchie scorte finiscono. La linea deve costruire la vecchia versione e la nuova versione nello stesso turno, a volte nella stessa ora, e l'istruzione sullo schermo deve essere giusta per l'unità davanti all'operatore, non per l'unità che c'era dieci minuti fa.

La regola di qualità fa parte della configurazione, che è la parte che i disegni non mostrano mai. La variante tedesca è testata a 1.500 volt e ispezionata per la codifica del connettore. La variante ferroviaria riceve lo stesso test più una scansione di vibrazione e un controllo a raggi X per i vuoti nella colata, in tre punti per unità. La variante di Vicenza salta la vibrazione e aggiunge un burn-in di quattro ore, perché la macchina in cui va funziona calda. Un'unità testata con la regola sbagliata non è un'unità con un difetto. È un'unità con una prova mancante, e la prova mancante è ciò che un auditor trova sei mesi dopo, su un registro che dice che il test è stato fatto, perché il test che è stato fatto era quello sbagliato.

E la quarta cosa è l'equilibrio. Una linea a modello misto è bilanciata attraverso la sequenza, non all'interno dell'unità. Centoquattro unità in un turno di sette ore e mezza è una ogni quattro minuti e venti secondi, e questo è il takt. Ma le varianti non costano lo stesso numero di secondi: l'unità ferroviaria richiede quaranta secondi in più rispetto a quella tedesca, e il suo cambio di attrezzatura richiede novanta secondi in più. Metti tre unità ferroviarie di seguito e la linea consuma il margine delle unità circostanti; distribuiscile e la media regge. Questo è un problema di pianificazione, non di studio del lavoro, ed è il motivo per cui la stampa della sequenza all'Elmec ha una firma sopra.

## La Codifica Sbagliata

L'unità SN-8842 è una variante ferroviaria, e il cablaggio non si inserisce. Marchetti lo spinge una volta, guarda il connettore, e guarda di nuovo, perché il connettore è della forma sbagliata. Non rotto: sbagliato. La codifica sull'alloggiamento è una coppia di creste stampate che lasciano entrare solo il plug corretto, e le creste su questa unità sono nella posizione che appartiene alla variante tedesca.

Lei toglie l'unità dall'attrezzatura e la porta all'estremità del kit, dove il rotolo di connettori è ancora sullo scaffale con l'etichetta rivolta verso l'esterno. L'etichetta dice CN-5518, codifica B, 312 pezzi, ricevuto questa mattina alle 06:40. L'istruzione di lavoro per la variante ferroviaria dice codifica A. Il contenitore sullo scaffale è nella posizione dove vive la codifica A, ed è lì dalle 06:40, e alimenta la linea dalle 07:10.

Corrà è alla stazione di test in novanta secondi, perché Marchetti l'ha chiamata sull'interno e ha detto quattro parole: "Codifica sbagliata. Intero rotolo."

"Ferma la linea," dice Corrà.

Il supervisore di linea ferma la linea. Il nastro trasportatore continua per qualche secondo vuoto e poi si ferma, e il suono di una linea ferma in un impianto elettronico è il suono di una dozzina di persone che respirano e una ventola.

"Dove sono le spedizioni?"

"Due sul molo," dice il supervisore. "Vicenza e quella tedesca. Quella ferroviaria va venerdì."

"Nessuno le tocchi."

Alle 14:13 l'agente è già al lavoro, e ciò che fa nei successivi venticinque minuti è il motivo per cui esiste questo capitolo.

La prima cosa è la traccia. Il rotolo CN-5518 è arrivato alle 06:40 ed è stato kitato alle 06:55, e ogni unità che ha usato un connettore da esso, o è kitata per usarne uno, è collegata al lotto da un registro di genealogia che viene scritto al momento dell'assemblaggio e non al momento della spedizione. L'agente percorre il link in entrambe le direzioni: dal lotto alle unità, dalle unità agli ordini, dagli ordini ai clienti, e dalle unità ai due pallet sul molo. Ci vogliono undici minuti, e produce un elenco di 312 unità: 210 che non hanno ancora raggiunto la stazione di assemblaggio e possono essere re-kitate da stock, 40 che sono costruite e possono essere rilavorate, e 62 che sono stampate nell'involucro ferroviario e non possono essere aperte senza distruggerle.

La seconda cosa è il blocco. Alle 14:14 le due spedizioni sul molo sono bloccate, e il sistema di spedizione rifiuta di stampare i documenti di trasporto, e un messaggio va al telefono del responsabile del magazzino, perché un blocco che esiste solo in un database è un blocco che un carrellista può annullare essendo disponibile.

Renzo, che gestisce il magazzino, è alla porta del molo alle 14:16 con i documenti di trasporto in mano e un'espressione che Corrà ha visto prima, che è l'espressione di un uomo il cui camion è prenotato per le quattro e a cui è stato detto che il camion non parte.

"Due ore," dice. "Posso tenerli due ore."

"Puoi tenerli finché qualità non li rilascia."

"E se qualità è a pranzo?"

"Allora aspettano che qualità finisca il pranzo."

La terza cosa è la sostituzione. C'è stock del connettore corretto, lotto CN-5502, abbastanza per 210 unità, e l'agente re-kita la linea da esso e re-sequenzia la giornata in modo che le unità già costruite tornino attraverso la stazione di test prima, perché il test è ciò che prova la sostituzione, e la data del cliente dipende dal test, non dalla costruzione.

La quarta cosa è il telefono. Tre clienti vengono chiamati tra le 14:26 e le 14:31, e nessuno di loro viene raccontato una storia. Al cliente tedesco viene detto che due pallet sono bloccati, che le unità saranno re-testate e spedite venerdì invece che giovedì, e che il guasto è un connettore che non si accoppia con il loro cablaggio, che è il guasto che avrebbero trovato nel loro controllo in entrata. Al cliente di Vicenza viene detto lo stesso, con una data. Al cliente ferroviario viene detto che 62 unità sono scarto e saranno ricostruite, e che la data slitta di quattro giorni, e che la ricostruzione è già sulla linea.

La quinta cosa è il documento. Alle 14:38 l'istruzione di lavoro per la variante ferroviaria va alla revisione D, con la codifica richiamata in una casella invece di una riga di testo, e il controllo di ricevimento per i connettori guadagna un passo: codifica verificata rispetto all'istruzione di lavoro al ricevimento merci, con fotografia, prima che il rotolo vada sullo scaffale. Quel passo è quello che avrebbe evitato tutto il pomeriggio, ed è l'unica parte della risposta che conterà ancora tra un anno.

## Cosa la Traccia Avrebbe Richiesto

Un MES tradizionale avrebbe rilevato il difetto, e lo avrebbe rilevato nel posto giusto.

Alle 14:12 l'unità fallita sarebbe stata registrata contro la stazione di test, con un codice di difetto, e l'unità sarebbe andata in un'area di quarantena con un cartellino rosso. Il MES avrebbe saputo che SN-8842 ha fallito, e avrebbe saputo il test che ha fallito, e avrebbe prodotto un registro di non conformità con il numero di serie e il codice. Questo è il comportamento corretto, ed è il comportamento per cui lo stabilimento ha pagato.

Quello che non avrebbe saputo è l'estensione. La domanda alle 14:13 non è *cosa c'è che non va in questa unità*; è *quali altre unità hanno lo stesso connettore*, e quella domanda richiede un link da un lotto di componenti a un numero di serie, e il link deve esistere per ogni unità, e deve essere interrogabile nella direzione del lotto. In uno stabilimento dove la genealogia vive nel MES per la scheda e in un foglio di calcolo per il connettore e in un altro foglio di calcolo per l'involucro, la domanda riceve risposta da tre persone che aprono tre file e le abbinano a mano, e la risposta arriva in tre giorni, e a quel punto i pallet sono già partiti.

Quindi la sequenza tradizionale è questa. La linea si ferma, il supervisore chiama il magazzino, il magazzino dice che i pallet sono partiti alle 14:05, il responsabile qualità apre la procedura di richiamo, e l'azienda passa i successivi tre giorni a ricostruire quali delle 312 unità hanno il connettore sbagliato, mentre i clienti li installano. Il richiamo costa €28.000 in trasporti e note di accredito, e costa qualcosa che non appare nei conti, che è la frase nella scheda valutazione del fornitore del cliente che dice *contenimento: tre giorni*.

Ecco il log.

```
14:12:07  SN-8842 fallisce test finale: connettore non si inserisce, codifica B, WI dice A
14:13:20  lotto CN-5518, 312 pezzi, ricevuto 06:40; posizione contenitore A, etichetta B
14:14:30  azione: entrambe le spedizioni bloccate; documenti di trasporto bloccati alla stampa
14:24:10  genealogia chiusa: 312 unità; 210 da re-kitare, 40 rilavorare, 62 scarto
14:25:02  azione: linea re-kitata da CN-5502; rilavorazione e ricostruzione sequenziate
14:26:40  chiamate: tre clienti, 2 a 4 min ciascuno; date ristabilite per iscritto
14:38:15  WI-214 rev D emessa; QR-88 rev C aggiunge controllo codifica al ricevimento merci
```

Sette righe, e la terza è quella che ha risparmiato i €28.000. Il resto è ciò che fa un buon stabilimento; il blocco è ciò che fa un buon sistema, perché il blocco è la decisione che deve essere presa nei quattro minuti tra la scoperta e il camion.

L'obiezione è quella che viene dal magazzino, ed è pratica. Un sistema che può bloccare un documento di trasporto è un sistema che può fermare i ricavi dell'azienda, e il responsabile del magazzino è in questo settore da vent'anni e ha visto cosa succede quando un blocco software è sbagliato: un camion resta al cancello, la linea del cliente si ferma, e nessuno riesce a trovare la persona che può rilasciare il blocco.

La risposta è che il blocco non è dell'agente da rilasciare, e non è del responsabile del magazzino da annullare. Appartiene al responsabile qualità, il cui nome è sul rilascio, e il rilascio è una firma, e la firma richiede novanta secondi perché il responsabile qualità è nell'edificio e ha un telefono. Il blocco è economico perché è reversibile in novanta secondi, e il richiamo è costoso perché non è reversibile affatto. Quell'asimmetria è la stessa di quella dell'impianto a lotti, in una valuta diversa: un pallet bloccato costa un giorno, e un difetto spedito costa un cliente.

## L'Aritmetica di 312

L'aritmetica del pomeriggio è piccola, il che è esattamente il motivo per cui vale la pena farla, perché i numeri piccoli sono quelli che uno stabilimento può permettersi di gestire correttamente.

L'esposizione è di 312 unità a €210 ciascuna, che sono €65.520 di prodotto che potrebbe dover essere sostituito. Questo è il numero che sarebbe stato a rischio se la traccia avesse richiesto tre giorni, e il numero non è la perdita; è la dimensione della domanda.

La perdita, di fatto, è la rilavorazione e lo scarto. Quaranta unità sono rilavorate a circa €55 ciascuna, che sono €2.200, e 62 unità sono scartate al costo del materiale di circa €90 ciascuna, che sono €5.580, tranne che il numero dell'agente per lo scarto è €3.100, perché la maggior parte delle 62 viene recuperata: il modulo, il dissipatore e l'involucro vengono rimossi e tornano a stock, e solo la scheda e il connettore sono persi. Quindi il pomeriggio costa allo stabilimento circa €5.300 in rilavorazione e scarto, più gli straordinari di venerdì per ricostruire le 62, che sono dentro il budget della settimana perché la linea doveva funzionare venerdì comunque.

Il controfattuale è il richiamo. Un richiamo delle unità spedite costa €28.000 in trasporti e note di accredito, e questa è la versione ottimistica, perché assume che i clienti non abbiano ancora installato le unità. Se lo hanno fatto, il numero include un tecnico, uno stop di produzione presso lo stabilimento del cliente, e il tipo di conversazione che cambia un rapporto con un fornitore.

Undici minuti di traccia contro tre giorni. Cinquemila euro contro ventotto. Questa è l'aritmetica, e non è l'aritmetica di una decisione eroica. È l'aritmetica di una query che poteva avere risposta perché i dati erano stati mantenuti nella forma giusta.

## Una Macchina con Opzioni

L'idea che una fabbrica possa assemblare un prodotto secondo la configurazione del cliente, da moduli standard, a un prezzo e a una velocità che un prodotto su misura non potrebbe mai eguagliare, è solitamente datata a un martedì di agosto del 1981.

Il 12 agosto 1981, IBM annunciò il Personal Computer, il modello 5150. Non fu il primo personal computer e non fu il migliore, ma fu il primo che una grande azienda sostenne, e fu costruito in un modo che cambiò la produzione. La macchina era una scatola standard con un insieme di slot, e il cliente sceglieva la memoria, le unità disco, il display e le schede adattatore, e la fabbrica assemblava la combinazione scelta da moduli prodotti in grandi volumi. Le opzioni erano poche secondo gli standard moderni, e l'idea era enorme: il prodotto era una piattaforma, e la configurazione era l'ordine.

Tre anni dopo, nel 1984, uno studente in Texas avviò un'azienda che vendeva computer assemblati dopo l'arrivo dell'ordine, e il modello si diffuse fino a diventare il modo predefinito per acquistare una macchina. L'intuizione di Dell non fu il computer. Fu la sequenza: tenere i moduli, prendere l'ordine, costruire l'unità, spedirla, e lasciare che la configurazione del cliente sia l'unico inventario che porti. È la stessa intuizione di quella dell'Elmec, e ha la stessa debolezza, che è che uno stabilimento che costruisce dopo l'ordine non ha un buffer di prodotti finiti dietro cui nascondersi quando un componente è sbagliato. Il buffer è l'informazione.

Il controller dell'Elmec è un 5150 in una scatola grigia. I moduli sono standard, la configurazione è l'ordine, e lo stabilimento non ha un magazzino di unità finite su cui fare affidamento, perché un'unità finita per il cliente tedesco è un'unità morta per il cliente ferroviario. Quello che ha invece è una genealogia, un'istruzione di lavoro che cambia con il numero di serie, e una regola di qualità diversa per ogni variante, perché il test della variante ferroviaria include un passaggio di vibrazione che quella tedesca non richiede.

Alle 16:40 la linea è di nuovo in funzione, e la sequenza è stata ricostruita attorno alle 210 unità re-kitate e alle 40 che sono tornate attraverso la stazione di test. Corrà firma una seconda stampa, e Marchetti fa passare la prima unità ferroviaria attraverso l'attrezzatura, e il cablaggio si inserisce con un clic che tutti nella stanza sentono. I due pallet sul molo sono ancora lì, e ci resteranno fino a venerdì, e il cliente tedesco ha la data per iscritto.

L'elettronica può essere rilavorata. Un connettore viene tolto da una scheda, una scheda va in un contenitore, un'unità viene ricostruita venerdì, e la perdita è un numero in un rapporto e una lezione in un'istruzione di lavoro.

Una bottiglia d'acqua non può essere rilavorata. Se qualcosa è sbagliato dentro una bottiglia sigillata su un pallet in un supermercato in Trentino, non c'è rilavorazione, nessuna sostituzione, e nessun venerdì. C'è un richiamo, una troupe televisiva, e un telefono che non smette di squillare.
