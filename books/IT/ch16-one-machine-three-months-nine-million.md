# Capitolo 16 --- Una macchina, tre mesi, nove milioni

C'è un buco nella sala di montaggio della Bertolini Impianti. Sono le 6:55 di un lunedì dell'ottava settimana, e il buco è dove dovrebbe essere il telaio fuso.

Il buco è la baia tre, e non è un buco nel pavimento. È un buco a forma di macchina: un rettangolo di gesso sul calcestruzzo di undici metri per tre, due cavalletti d'acciaio alle estremità, un set di bulloni di ancoraggio in maniche di carta, e sopra, parcheggiato e in attesa, un carro ponte con il gancio all'altezza del petto. Intorno al buco la sala è piena. La baia uno ha un'incartatrice a metà costruzione, i suoi pannelli in acciaio inox appoggiati a un cavalletto nell'ordine in cui verranno montati. La baia due ha una macchina nella fase elettrica, un uomo su una scala con un portacavi, e l'olio da taglio che proviene dall'area di lavorazione in fondo all'edificio. La baia quattro ha una macchina quasi finita, avvolta in film estensibile dalla vita in giù come qualcosa che viene preparato per un viaggio.

Sofia Bertolini percorre la sala a quest'ora perché la sala le dice la verità in un modo che il rapporto di progetto non fa. Ha trentiquattro anni e gestisce questi progetti da sei anni, e ha imparato che il rapporto è un sommario di intenzioni mentre il pavimento è un sommario di fatti. La baia tre è un fatto. Il telaio che ci va è una fusione, cinque tonnellate di ghisa, ordinata a febbraio da una fonderia di Modena, promessa per la fine della settima settimana, e non c'è.

Una macchina per imballaggio come quella della baia tre non è un prodotto nel senso in cui un bicchiere è un prodotto. È un progetto con un numero di serie. Sono nove milioni e quattrocentomila euro, ci vogliono novanta giorni dal rilascio dei disegni al test di accettazione in fabbrica, e viene costruita per un'azienda alimentare in Baviera che intende inserirla in uno stabilimento che attualmente è un campo con una lastra di cemento. La macchina riempirà, sigillerà e inscatolerà ottomila vassoi all'ora. Sarà l'unica del suo genere, perché il vassoio del cliente non è come gli altri vassoi, e la linea del cliente non è come le altre linee, e l'intera ragione per cui esiste la Bertolini è che qualcuno deve costruire la cosa che non esiste ancora.

Alle 6:55 la macchina è in programma. Bertolini lo sa perché ha controllato alle 6:40, e il programma lo diceva, e il programma è stato giusto per otto settimane, cosa che in questo settore è una specie di miracolo. Alle 9:20 il telefono squilla e il miracolo finisce.

## Un ordine, una distinta base

La forma di produzione si chiama engineer-to-order, e il nome è accurato in un modo in cui la maggior parte dei nomi nella manifattura non lo sono. Il cliente non ordina una macchina da un catalogo. Il cliente ordina una macchina che deve essere progettata, e la progettazione fa parte dell'ordine, e l'ordine è per un'unica unità.

Tutto nello stabilimento deriva da questo. Non esiste una cosa come una distinta base standard, perché non esiste una macchina standard. C'è una distinta base per l'ordine 214, e ha 4.300 righe, e 900 di queste sono uniche per questa macchina, e alcune sono state create il mese scorso. Anche il ciclo di lavorazione è unico: la sequenza di operazioni che trasforma acciaio e componenti acquistati nella macchina 214 esiste una sola volta, per questo ordine, e non sarà mai più utilizzata in quella forma esatta.

Questo cambia ciò che il software deve fare. In una vetreria, il MES protegge un ritmo; in uno stabilimento come la Bertolini, non c'è un ritmo da proteggere, perché non c'è ripetizione. Quello che c'è, invece, è una catena di dipendenze, e il compito del sistema è sapere quale anello è portante. Il telaio è un anello. Il riduttore è un anello. L'approvazione dei disegni elettrici da parte del cliente è un anello. La gru che solleva il telaio nella baia è un anello, ed è prenotata per un giorno specifico, e se il telaio non c'è la gru non c'è, perché va a un altro lavoro.

La disciplina che dà nome a questo è la critical chain, che Eliyahu Goldratt descrisse alla fine degli anni '90 come un'applicazione della sua teoria dei vincoli alla gestione dei progetti. L'idea è semplice e scomoda. Ogni attività in un piano di progetto porta con sé un margine di sicurezza nascosto, perché chi stima sa che le cose vanno storte e gonfia la stima. Quando le attività sono concatenate, i margini non si sommano a sicurezza; si sommano a ritardo, perché un'attività che finisce in anticipo è seguita da un'attività che inizia in ritardo, e il margine viene consumato dallo spazio tra di esse piuttosto che dal lavoro. Il metodo della critical chain toglie i margini dalle singole attività e li mette in un unico buffer alla fine della catena, e poi gestisce il buffer come un numero: quanto è stato consumato, da chi, e perché.

Per la macchina 214 la critical chain va dal rilascio dei disegni attraverso la fabbricazione, il montaggio e il test di accettazione in fabbrica. Il telaio è su di essa, e il telaio non ha float, che è un modo educato di dire che ogni giorno in cui il telaio è in ritardo è un giorno in cui la macchina è in ritardo.

![Diagramma](../../assets/diagrams/d16-project-phases.IT.svg)

L'altra cosa che è diversa qui è il documento. In uno stabilimento che produce mille parti identiche, il disegno è un riferimento. In uno stabilimento che produce una sola macchina, il disegno è il prodotto, e la macchina è il disegno reso fisico. Quindi la documentazione non è cartaccia intorno al lavoro; è il lavoro. Ci sono 1.900 disegni per la macchina 214, e ognuno di essi ha una revisione, e la revisione in officina deve essere la revisione in ufficio, altrimenti un uomo farà un foro dove il progetto precedente aveva un bossolo.

Questo è ciò che è una modifica ingegneristica: una decisione di rendere il disegno diverso, presa dopo che il lavoro è iniziato. Arriva come un ECN, un engineering change notice, con un numero, una ragione e un'effettività, e l'effettività è la parte difficile. Un cambiamento facile alla seconda settimana è costoso alla nona, perché alla nona settimana il materiale è tagliato. Il compito del sistema è sapere, per ogni cambiamento, quali pezzi fisici tocca e quali no, e rendere la risposta vera sul pavimento prima che sia vera sullo schermo.

E l'ultima cosa è il numero di serie. La macchina 214 è un'unica unità con una sola storia, e la storia è il registro as-built: ogni sottoassemblaggio, ogni test, ogni non conformità, ogni rilavorazione, ogni certificato, legati al numero e conservati per vent'anni, perché il cliente venderà vassoi per vent'anni e chiamerà la Bertolini ogni volta che qualcosa cigola.

## La fonderia di Modena

Il telefono squilla alle 9:20, ed è Bassi, che possiede la fonderia di Modena, e che ha sessantun anni e fonde per la Bertolini da diciannove anni.

«Sofia. Il telaio si è incrinato nello stampo.»

«Ripeti.»

«Si è incrinato durante il raffreddamento. Una hot tear, sulla terza gamba. Non è una piccola incrinatura, è una gamba. Dobbiamo rifare il modello e rifondere. Tre settimane.»

«Bassi, la macchina è nella sala. La baia è vuota. La gru è prenotata per giovedì.»

«Lo so. Mi dispiace. Tre settimane.»

Lei posa il telefono e resta nel corridoio con la mano ancora sul ricevitore. Tre settimane su un progetto di novanta giorni sono un terzo del progetto. Fa l'aritmetica che ogni project manager fa nei primi dieci secondi, che è l'aritmetica della clausola penale: 2 percento del valore del contratto a settimana di ritardo, con un tetto del 10 percento. Il 2 percento di 9,4 milioni di euro è 188.000 euro a settimana, e tre settimane sono 564.000 euro, e questo prima che qualcuno conti la linea del cliente ferma in un campo in Baviera.

Klaus Wagner è nella sala quando lei torna. Wagner è l'ingegnere residente del cliente, inviato dalla Baviera per la durata della costruzione, e ha un ufficio grande come un ripostiglio accanto alla sala di montaggio e l'abitudine di presentarsi esattamente nel momento sbagliato, che è il suo lavoro.

«Il telaio?» dice.

«Hot tear. Tre settimane.»

Wagner guarda la baia tre per un po'. Non è un uomo teatrale, e non dice nulla sulle penali, perché non deve.

«Allora siamo in ritardo,» dice.

«Allora siamo in ritardo,» dice Bertolini, «a meno che non lo siamo.»

Alle 9:24, mentre i due sono ancora in piedi davanti al rettangolo di gesso, l'agente chiama il cellulare di Wagner. Chiama l'ingegnere del cliente e non il direttore dello stabilimento, perché la prima decisione che deve essere presa è quella del cliente. Nei quattro minuti dalla chiamata di Bassi, ha fatto cinque cose: ha confermato il ritardo per iscritto con la fonderia, ha ricostruito la sequenza di montaggio attorno al telaio mancante, ha calcolato cosa fa la nuova sequenza al test di accettazione in fabbrica, ha aperto una seconda fonte per le fusioni, e ha redatto la modifica che il ritardo rende possibile.

Il ri-sequenziamento è la parte che conta e la parte difficile da spiegare a qualcuno che non ha costruito una macchina. Il montaggio della 214 era pianificato come una sequenza: telaio prima, poi il gruppo di trasmissione, poi i quadri elettrici, poi gli idraulici, poi le protezioni, poi il test. Con il telaio mancante, il primo passo non può iniziare, e un piano che rispetta la sequenza si ferma. Ma la sequenza non è l'unico ordine in cui il lavoro può essere fatto. I quadri elettrici possono essere costruiti e cablati su banco, perché si bullonano al telaio alla fine. L'unità di potenza idraulica può essere assemblata e testata sul proprio skid. I pannelli di protezione possono essere tagliati e verniciati. Quello che non può essere fatto è l'allineamento del gruppo di trasmissione, che ha bisogno che il telaio sia lì e sia in bolla.

Quindi l'agente non ferma il progetto. Sposta 340 ore di lavoro fuori dalla critical chain e sul banco, dove possono essere eseguite in parallelo con la fonderia, e lascia l'allineamento e il montaggio finale dove sono, alla fine, in attesa del telaio. L'effetto sulla data del test non è di tre settimane. È di nove giorni, perché nove giorni è la quantità di lavoro che non può essere spostata.

Alle 9:41 apre una seconda fonte. C'è una fonderia a Brescia, Corradi, che ha già fuso per la Bertolini e ha capacità a luglio, e l'agente le invia i disegni per i prossimi tre telai di questa famiglia, non quello di Modena, e chiede un preventivo e una data. Il preventivo torna a 7.000 euro in più per telaio. Questo è il prezzo di non avere un singolo punto di fallimento, ed è un prezzo che appare diverso il giorno in cui il singolo punto fallisce.

Alle 10:05 apre l'ECN-311. La sede del cuscinetto sull'estremità di trasmissione è stata oggetto di una lunga disputa tra il reparto ingegneristico della Bertolini e quello del cliente, perché il progetto originale ha una modalità di vibrazione all'estremità superiore della gamma di velocità, e la correzione è una sede più pesante che avrebbe richiesto la ri-lavorazione del telaio. Il telaio viene rifuso comunque. La modifica può essere fatta al costo di una revisione del disegno e di un nuovo modello, invece del costo di una rilavorazione.

Wagner prende la chiamata in piedi nella sala, e fa tre domande, e la terza è quella che conta.

«Se accettiamo nove giorni, cosa dico al mio consiglio?»

«Dì loro che il test è il ventuno giugno e la consegna è il ventisei giugno, che è la data contrattuale, perché useremo il float nella fase di spedizione e installazione. E dì loro che la sede del cuscinetto è revisionata, e la modalità di vibrazione è sparita, senza costi.»

C'è una pausa sulla linea, e Bertolini, che sta guardando il volto di Wagner, vede il momento in cui l'aritmetica atterra. Nove giorni sul test, zero giorni sulla consegna, e un difetto risolto gratis è una storia migliore di tre settimane di ritardo e un problema di vibrazione scoperto in Baviera.

«Mandami la milestone rivista per iscritto,» dice Wagner. «Oggi.»

## Cosa avrebbe detto il Gantt

Un MES tradizionale avrebbe fatto ciò che fanno i sistemi di progetto, ovvero colorare la barra di rosso.

Alle 9:20 il compito del telaio si sarebbe spostato, la data di fine sarebbe slittata, e ogni compito dipendente sarebbe slittato con esso, e il diagramma di Gantt avrebbe mostrato una cascata di barre rosse che termina in un test di accettazione in fabbrica tre settimane dopo rispetto al previsto. Non è niente. Una cascata di barre rosse è una dichiarazione vera sul piano, ed è la dichiarazione di cui un project manager ha bisogno per iniziare a lavorare.

Ma il grafico sarebbe stato un'immagine della conseguenza, non una proposta sulla causa. Non avrebbe saputo che 340 ore di assemblaggio potevano essere spostate sul banco, perché quella conoscenza risiede nel ciclo di lavorazione e nelle teste dei montatori, e il ciclo di lavorazione nel sistema diceva *telaio prima*. Non avrebbe chiamato la fonderia di Brescia, perché la fonderia è un record del fornitore, non una decisione. Non avrebbe aperto l'ECN, perché l'ECN è una conversazione tra due dipartimenti di ingegneria. E non avrebbe chiamato Wagner, perché l'ingegnere del cliente è una persona, e il sistema non aveva un telefono.

Quindi il project manager sarebbe tornato dalla sala, avrebbe guardato le barre rosse, e avrebbe iniziato a telefonare. Avrebbe passato due giorni al telefono: con la fonderia, per vedere se tre settimane potevano diventare due; con il cliente, per chiedere una proroga; con il suo responsabile della produzione, per vedere se la baia potesse essere usata per qualcos'altro nel frattempo. Due giorni non sono un'esagerazione; è ciò che produce l'aritmetica di un progetto come questo, perché ogni chiamata deve essere preparata, e ogni risposta cambia il piano, e il piano deve essere ridisegnato prima della chiamata successiva.

Alla fine dei due giorni avrebbe ottenuto la maggior parte di ciò che l'agente ha ottenuto in quarantacinque minuti, e lo avrebbe ottenuto più tardi, e il ritardo sarebbe stato di tre settimane invece di nove giorni, e la penale sarebbe stata di 564.000 euro, e la sede del cuscinetto sarebbe ancora quella vecchia.

Ecco il log.

```
09:22:14  frame FC-214-01: hot tear at casting; foundry quotes 21 days
09:22:40  critical chain: frame float 0; FAT W11 exposed; penalty 564k
09:23:05  action: 340 h of assembly moved to bench; bay 3 sequence rebuilt
09:23:31  action: FAT 12 June to 21 June; delivery 26 June held on shipping float
09:24:02  call: Wagner, 6 min 20 s; revised milestone proposed, written to follow
09:41:10  second source: Corradi, Brescia; frames 2 to 4 at +7k each
10:05:22  ECN-311 opened: bearing housing rev C; pattern change, no rework
```

Sette righe, e le prime due sono la situazione e le ultime cinque sono la risposta. Una persona che le legge alla fine della giornata può ricostruire l'intera decisione, che è il test che applicherei a qualsiasi log.

L'obiezione qui è diversa da quelle dei capitoli precedenti, e proviene dal reparto ingegneristico. Un sistema che ri-sequenzia l'assemblaggio, qualifica una seconda fonderia e apre una modifica ingegneristica nella prima ora è un sistema che prende tre decisioni che appartengono a tre persone diverse. Il responsabile della produzione possiede la sequenza. Il responsabile degli acquisti possiede la seconda fonte. Il capo ingegnere possiede l'ECN. Cosa dà all'agente il diritto di toccare tutte e tre?

Niente, a meno che l'envelope non lo dica, e l'envelope alla Bertolini è scritto in un modo che vale la pena descrivere perché è il più conservatore di questo libro. L'agente può ri-sequenzare il lavoro all'interno della sala purché non cambi una data di test o una promessa al cliente; questa è l'autorità delegata del responsabile della produzione, esercitata ogni ora. Può richiedere un preventivo a un fornitore approvato ma non effettuare un ordine sopra i 25.000 euro; i telai di Corradi sono andati al responsabile degli acquisti alle 11:00 con una raccomandazione allegata. E può aprire un ECN ma non approvarne uno; l'ECN-311 è andato al capo ingegnere alle 10:40, e lui lo ha firmato alle 14:20 dopo aver cambiato una tolleranza.

Ciò che l'agente ha fatto nella prima ora non è stato decidere tre cose. Ha preparato tre decisioni, nella forma in cui ogni proprietario poteva prenderle, e ha fatto la parte che è puro lavoro: l'aritmetica della nuova sequenza, i disegni per il preventivo, la bozza della modifica. Le decisioni sono prese dalle persone, lo stesso giorno, agli orari in cui le avrebbero prese comunque. La differenza è che vengono prese lunedì invece che mercoledì.

## L'aritmetica di tre settimane

La clausola penale è l'aritmetica più semplice del libro, e vale la pena farla lentamente perché spiega perché i project manager invecchiano.

Il contratto è di 9,4 milioni di euro. La clausola dice il 2 percento del valore del contratto per ogni settimana di ritardo, con un tetto del 10 percento. Il 2 percento di 9,4 milioni di euro è 188.000 euro, e tre settimane sono 564.000 euro. Il tetto è di 940.000 euro, quindi un ritardo di tre settimane è dentro il tetto e non c'è sollievo in esso: il cliente prende i soldi e il fornitore subisce la perdita.

Contro questo, il ri-sequenziamento costa 38.000 euro in straordinari, perché il lavoro sul banco deve essere fatto la sera per tenere liberi i montatori per il telaio quando arriva, e 11.000 euro in trasporto urgente, perché due componenti acquistati devono essere volati invece di spediti. Sono 49.000 euro, e riacquistano nove giorni della data del test e tutte e tre le settimane della data di consegna.

La seconda fonderia costa 7.000 euro in più per telaio, e ci sono quattro telai nella famiglia di macchine, quindi 28.000 euro per macchina, e rimuove la condizione che ha prodotto la crisi. Se sia economico o costoso dipende da quanto spesso una fonderia incrina una fusione di cinque tonnellate, e la risposta alla Bertolini è una volta in diciannove anni, che sembra mai finché non sei il progetto in cui è successo quel una volta.

E poi c'è il numero che non appare mai nel contratto: la linea del cliente. La macchina riempie ottomila vassoi all'ora, e lo stabilimento in Baviera è un campo con una lastra sopra, e ogni settimana in cui la macchina è in ritardo è una settimana in cui il lancio del cliente si sposta, e un lancio che si sposta costa denaro che nessuna clausola penale recupererà mai. Ecco perché Wagner non urla per i 564.000 euro. Non sta proteggendo la penale. Sta proteggendo una data che ha già promesso a qualcun altro.

## Quattro milioni di mattoni

La cupola di Santa Maria del Fiore a Firenze è la più grande cupola in muratura mai costruita, ed è stata costruita senza la cosa che tutti pensavano una cupola necessitasse.

Filippo Brunelleschi la iniziò nel 1420 e la terminò nel 1436, ed è larga quarantacinque metri alla base e si innalza a un'altezza che nessuna centina, nessun impalcatura di legno, avrebbe potuto raggiungere dal pavimento della cattedrale. Il modo convenzionale per costruire un arco o una cupola è costruire un telaio di legno sotto, posare la pietra sul telaio, e togliere il telaio quando la malta si è indurita. Per la cupola di Firenze quel telaio avrebbe richiesto una foresta e una fortuna, e Brunelleschi non lo costruì. Costruì la cupola in corsi di pietra disposti a spina di pesce, ogni corso che sostiene quello sopra ed è sostenuto da quello sotto, e costruì due gusci, uno interno e uno esterno, legati tra loro da costole, così che l'intera cosa era una catena di dipendenze in cui ogni elemento era tenuto dagli elementi intorno.

Quattro milioni di mattoni, più o meno, e nessuno di essi poteva essere posato nell'ordine sbagliato. La cupola è un progetto, non un prodotto: ha una critical chain, e la catena corre attraverso i corsi, e se un corso è in ritardo tutto aspetta, perché il corso successivo non ha nulla su cui stare.

Gli uomini che la costruirono capirono qualcosa che il diagramma di Gantt riscoprì cinque secoli dopo: in un progetto, la sequenza è il prodotto. Non puoi parallelizzare la posa di un corso, ma puoi parallelizzare quasi tutto il resto, e l'arte è sapere quale è quale. Brunelleschi passò anni prima che il primo mattone fosse posato su modelli, disegni e discussioni con i sovrintendenti della cattedrale, e le discussioni erano sulla sequenza, perché la sequenza era l'unica cosa che poteva fallire.

La macchina 214 è una cupola con un numero di serie. Il telaio è il corso che deve esserci prima che il successivo possa essere posato, e i quadri elettrici sono le pietre che possono essere tagliate e lavorate nel cortile mentre il corso aspetta. La differenza è che Brunelleschi non aveva un telefono, e nessuna fonderia a Brescia, e nessun modo di sapere alle nove del mattino che la fusione si era strappata, e nessun modo di spostare 340 ore di lavoro su un banco nella stessa ora. Aveva un modello e una catena di dipendenze e una vita, e li usò abbastanza bene da finire.

La Bertolini ha un modello anche lei, ed è nel cloud, e conosce il ciclo di lavorazione, il float, la clausola penale e il numero di telefono dell'ingegnere del cliente. Non è la stessa cosa che essere Brunelleschi. È la stessa cosa che avere un impiegato molto bravo che non dorme mai, e in un'attività a progetto l'impiegato è dove sono i soldi.

Il test sulla 214 avviene il 21 giugno, e la macchina spedisce il 26 giugno, e il lancio del cliente non si sposta. Nella sala, la baia tre è vuota per altre tre settimane e poi non lo è più, e la gru torna di giovedì, e il telaio entra, e i montatori fanno in nove giorni ciò che il piano aveva dato loro tre settimane per fare, perché il lavoro sul banco è già fatto.

Alcune officine producono una macchina all'anno. Altre producono tutto una volta, in lotti di uno, su macchine già prenotate, per clienti che ne hanno bisogno venerdì.

Officine Valli, a Brescia, ha quattordici lavori in coda e cinque macchine, e alle 10:20 di un martedì mattina una di esse perde il suo mandrino.
