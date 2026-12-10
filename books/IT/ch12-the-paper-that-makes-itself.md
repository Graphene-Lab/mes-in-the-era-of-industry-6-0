# Capitolo 12 --- La carta che si fa da sé

La stampante nella scatola di vetro accanto alla linea due si inceppa sempre nello stesso punto, sul terzo foglio, e la donna che la ripara ha smesso di esserne infastidita e ha iniziato a trattarla come una caratteristica del mattino. Si chiama Rosanna. Lavora alla Vetreria Bosco da diciannove anni, e negli ultimi undici il suo lavoro ha avuto una sola frase nella descrizione: lei fa firmare i documenti.

La mattina che ho passato con lei, i documenti erano un documento di trasporto per un camion già al cancello, e un registro di lotto per un ordine che l'auditor di un cliente aveva richiesto per iscritto. Il documento di trasporto era di una pagina e richiedeva una firma, quella del responsabile del magazzino, che era nel cortile con l'autista. Il registro di lotto era di quarantuno pagine e ne richiedeva quattro: il capo turno che ha eseguito l'ordine, il responsabile qualità che lo ha rilasciato, il direttore di stabilimento che ha approvato la deviazione, e il rappresentante qualità del cliente, che firma in fondo all'ultima pagina e la cui firma era stata richiesta undici giorni prima.

Il metodo di Rosanna è una cartellina di cartone con un percorso scritto a matita sopra. La cartellina va al cortile, torna, va in qualità, torna, va sulla scrivania del direttore di stabilimento, aspetta, torna. Il giorno che l'ho seguita, la cartellina è uscita dall'ufficio alle 8:40 ed è tornata alle 15:20 con tre delle quattro firme e un alone di caffè sulla pagina nove. La quarta firma è arrivata il martedì successivo, via email, come pagina scansionata, che Rosanna ha stampato e graffato alla cartellina, perché la cartellina è il documento e l'email no.

Il MES, nel frattempo, aveva l'intero lotto. Conosceva ogni parametro, ogni operatore, ogni lotto di materiale, ogni controllo in processo, ogni minuto della produzione. Ha stampato le quarantuno pagine alle 06:12 del mattino successivo alla chiusura del lotto, vale a dire le ha stampate circa nove ore dopo l'ultimo evento, e le ha stampate correttamente, e poi ha fatto l'unica cosa che sapeva fare con un pezzo di carta, che è niente.

La carta non aveva bisogno di esistere perché la fabbrica producesse i bicchieri. Doveva esistere perché la fabbrica fosse autorizzata a venderli, e perché il cliente fosse autorizzato a usarli, e perché l'auditor potesse dire, due anni dopo, che il lotto era stato realizzato secondo quanto previsto dal file. Questo è un requisito diverso dalla produzione, e funziona su un orologio diverso, e il divario tra i due orologi è dove lavora Rosanna.

## Otto documenti, una verità

Seguite un singolo ordine attraverso una fabbrica e contate i documenti che produce. Alla vetreria, l'ordine SO-8841 ne produce otto che contano.

Un preventivo, che è una promessa sul prezzo, con una data di validità e una serie di esclusioni che nessuno legge finché non c'è una discussione. Una conferma d'ordine, che è l'accettazione del cliente, e che nella maggior parte delle aziende è generata dall'ERP e inviata da una persona. Un ordine di produzione, che è l'istruzione della fabbrica a se stessa, e che porta con sé il ciclo di lavorazione, la distinta base e la data. Un'istruzione di lavoro, che è il disegno, la specifica, il foglio di setup, lo standard di imballaggio, e che deve essere la revisione che corrisponde all'ordine e non la revisione che era corrente quando il file è stato aperto. Un registro di lotto, o registro di produzione, che è la prova che la cosa è stata realizzata come istruito, con i parametri, i materiali, gli operatori, i controlli e le deviazioni. Un documento di trasporto, che trasferisce la custodia e fa partire l'orologio della fattura. Una fattura, che è il denaro. E un certificato di conformità, che è la dichiarazione dell'azienda, a proprio nome, che i beni soddisfano la specifica, ed è il documento che un funzionario doganale o l'auditor di un cliente chiederà per primo.

Il diagramma mostra la spina dorsale di quella catena, dal preventivo alla fattura. Il certificato di conformità non è un ulteriore anello di essa; si dirama dal registro di lotto, emesso quando l'ultima ispezione supera, ed è il documento che viaggia con i beni piuttosto che con il denaro.

Otto documenti. Una verità. La verità è l'ordine, e ognuno degli otto è una proiezione di esso in un linguaggio diverso: commerciale, operativo, legale, fiscale. Quando i otto concordano, l'azienda è coerente. Quando non concordano --- quando la fattura dice 24.000 e il documento di trasporto dice 23.760 e il registro di lotto dice 23.760 con 240 secondi --- il disaccordo non è un problema amministrativo. È un'azienda che non sa cosa ha venduto.

Nella maggior parte degli stabilimenti, gli otto sono prodotti da quattro sistemi e riconciliati da due persone. L'ERP fa il preventivo, la conferma, la fattura. Il MES fa l'ordine di produzione, il registro di lotto. Il sistema di ingegneria fa l'istruzione di lavoro. Il documento di trasporto è fatto da chiunque sia alla scrivania quando arriva il camion, e il certificato di conformità è fatto dal responsabile qualità in un modello che vive sul suo laptop e ha un numero di versione nel piè di pagina che nessuno aggiorna.

La riconciliazione è la cartellina di Rosanna. È un'unione manuale tra quattro sistemi, eseguita da una persona con una matita, e funziona perché lei è attenta, e fallisce alla velocità con cui falliscono sempre le unioni manuali attente, che è circa una volta al mese, e il fallimento viene sempre scoperto da qualcuno fuori dall'azienda.

## Cosa la legge intende per firmato

Il motivo per cui esiste la carta non è che le fabbriche amino la carta. È che la carta è la forma legale della produzione, e la legge è stata specifica su quella forma dal secolo scorso.

Nel 1997 il regolatore farmaceutico americano, la Food and Drug Administration, ha emesso una regola nota come 21 CFR Part 11, su registri elettronici e firme elettroniche. È stata scritta perché l'industria aveva iniziato a tenere i propri registri nei computer e i regolamenti, che erano stati scritti per la carta, dicevano cose come "firmato" e "datato" e non dicevano cosa significassero quelle parole quando la firma era una password e la data era un orologio di sistema.

La Parte 11 ha risposto con una serie di condizioni. Un registro elettronico che sostituisce un registro cartaceo deve essere affidabile e degno di fiducia, il che in pratica significa che il sistema è validato. Deve avere una pista di controllo: un registro sicuro, generato dal computer, con timestamp di chi ha creato, modificato o cancellato cosa, e la pista non deve essere oscurabile dalle persone che registra. L'accesso deve essere controllato, in modo che la persona che può inserire un risultato non sia la stessa persona che può approvarlo, o se sono la stessa persona, il sistema può provare quale cappello stavano indossando. E una firma elettronica deve avere due componenti distinti, un codice di identificazione e una password, deve registrare il nome a stampa del firmatario, la data e l'ora, e il significato della firma --- revisionato, approvato, rilasciato --- e deve essere collegata al registro in modo che non possa essere tagliata e incollata su un altro.

L'Europa è arrivata allo stesso posto per una strada diversa. La guida GMP per i prodotti medicinali ha un allegato sui sistemi computerizzati, Allegato 11, rivisto nel 2011, che richiede validazione basata sul rischio, accesso controllato, una pista di controllo che non può essere disattivata, backup, controllo delle modifiche e firme elettroniche che sono permanentemente collegate al loro registro e applicate dalla persona che firma. Accanto ad esso, un regolamento del 2014, noto come eIDAS, ha costruito un quadro europeo per l'identificazione elettronica e i servizi fiduciari, con tre livelli di firma, il più alto dei quali --- la firma elettronica qualificata --- ha l'effetto legale di una manoscritta.

Quei tre strumenti sono spesso citati come se fossero la stessa cosa, e non lo sono. La Parte 11 riguarda i registri che un regolatore richiede; l'Allegato 11 riguarda i sistemi computerizzati in un sistema qualità farmaceutico; eIDAS riguarda il peso legale di una firma oltre i confini. Ma convergono su una frase, e la frase è il motivo per cui esiste questo capitolo.

La frase è: la firma appartiene a una persona.

Non a un sistema, non a un processo, non a un ruolo. I due componenti della Parte 11 esistono proprio perché la firma non possa essere delegata a una macchina: un codice di identificazione e una password sono cose che una persona sa e può essere chiamata a riprodurre sotto giuramento. L'Allegato 11 dice che l'applicazione deve garantire che la firma sia applicata dalla persona che firma. eIDAS dice che una firma qualificata richiede un certificato che identifica una persona fisica. In tutti e tre, il firmatario è un essere umano con un nome, e il compito del software è rendere l'atto di firmare possibile, attribuibile e difficile da falsificare.

È qui che gran parte del marketing sulle fabbriche senza carta sbaglia. Non puoi automatizzare una firma, perché una firma è un atto di responsabilità, e la responsabilità è l'unica cosa che non può essere delegata a un sistema che non ha posizione legale. Quello che puoi automatizzare è tutto ciò che la circonda: l'assemblaggio delle prove, l'instradamento alla persona giusta, il controllo che la revisione sia quella giusta, il vincolo della firma al registro e l'archiviazione.

L'agente, in altre parole, non è il firmatario. È l'impiegato.

## L'impiegato

Un impiegato, nel senso antico, era la persona che preparava il documento in modo che il principale potesse firmarlo. L'impiegato raccoglieva le carte, controllava l'aritmetica, scriveva la copia in bella e la metteva davanti all'uomo con la penna nel momento in cui aveva quattro minuti. Un buon impiegato rendeva facile firmare e quindi rendeva l'atto di firmare attento, perché un principale a cui viene consegnato un documento ovviamente corretto lo legge, e un principale a cui viene consegnata una cartellina con quarantuno pagine e un alone di caffè legge l'ultima pagina.

Questo è il modello, ed è il motivo per cui il lavoro documentale dell'agente non è una funzione di stampa.

![Diagramma](../../assets/diagrams/d12-document-chain.IT.svg)

Il meccanismo è poco glamour. Ogni documento ha un modello, e il modello ha campi, e i campi sono collegati a dati che già esistono: l'ordine, il lotto, i lotti di materiale, i controlli, l'indirizzo del cliente, i termini del contratto. L'agente compila il modello dai dati, non dalla memoria di una persona, e renderizza un PDF. Il PDF è scritto come PDF/A, lo standard ISO per i documenti di archivio, che incorpora i caratteri e vieta le dipendenze esterne che fanno sì che un PDF di dieci anni si apra come una pagina vuota.

Poi il documento va a una persona, e la persona firma, e la firma è un evento. Ha un timestamp, un nome, un significato e un hash del documento a cui è allegata. Se il documento cambia di un carattere, l'hash cambia, e la firma non verifica più, e il sistema rifiuta di presentare la vecchia firma come se appartenesse al nuovo testo. Questo è ciò che "permanentemente collegato" significa in pratica: non una riga in un database, ma un fatto crittografico.

E poi il documento è archiviato, che è la parte di cui nessuno parla e per cui tutti pagano. Archiviato dove l'auditor cercherà, sotto il nome che l'auditor cercherà, con il periodo di conservazione richiesto dal regolamento, e con una copia in un secondo luogo, perché un registro che esiste in un solo posto è un registro che può andare perso in un unico incendio.

Alla vetreria, il primo documento che l'agente ha prodotto dall'inizio alla fine è stato il certificato di conformità. È una pagina singola, e prima richiedeva al responsabile qualità venti minuti e un modello sul suo laptop, ed era talvolta emesso con il numero di revisione sbagliato nel piè di pagina, che è il tipo di errore che costa una settimana a un confine. L'agente ora lo produce nel momento in cui l'ultima ispezione è registrata, con la revisione presa dall'ordine, e il responsabile qualità lo firma su uno schermo che le mostra tre cose: l'ordine, la revisione della specifica e il risultato dell'ispezione. Firma in circa quaranta secondi. Prima passava venti minuti e firmava senza guardare.

Ad Aurelia Farmaceutici, vicino a Latina, lo stesso atto richiede più tempo e vale di più. Marco Rinaldi è il responsabile qualità lì, e quando rilascia un lotto non firma una pagina; firma un registro che è già stato assemblato dal registro elettronico di lotto, dai risultati di laboratorio, dal registro delle deviazioni e dalla genealogia dei materiali, e lo schermo davanti a lui non gli permetterà di procedere finché non avrà scelto un significato. Digita il suo codice di identificazione, poi la sua password, e il sistema registra i due separatamente, perché la Parte 11 richiede due componenti distinti e una singola password non supererebbe il test. Poi sceglie tra rilascio, rilascio con deviazioni notate e rifiuto in attesa di indagine.

L'intero atto gli richiede circa novanta secondi, e i novanta secondi sono il punto. Le prove richiedevano undici giorni per essere assemblate con il vecchio metodo, e l'assemblaggio era fatto da due persone con una cartellina, e la cartellina era l'unico posto dove il risultato di laboratorio, la deviazione e il lotto di materiale erano mai stati nella stessa stanza. Ora sono nello stesso schermo, e lo schermo è il registro, e il registro non può essere modificato dopo che lui firma senza una nuova firma che dica perché.

Questo è ciò che fa l'impiegato. Non firma. Rende possibile il momento della firma, e rende il momento abbastanza breve che una persona impegnata possa comunque essere attenta.

## Controllo delle revisioni

L'errore documentale più costoso in una fabbrica non è un refuso. È il documento giusto alla revisione sbagliata.

Un'istruzione di lavoro che dice di serrare a 12 newton-metri quando la revisione corrente dice 14 non è un errore in un documento. È un errore in una macchina, fatto da una persona che ha fatto ciò che diceva la carta. La versione industriale classica è il disegno che è stato sostituito lunedì e stampato martedì da una cartella aggiornata mercoledì, e la parte che è stata fatta giovedì secondo la revisione di lunedì, e il cliente che la trova alla nona settimana.

Il controllo delle revisioni è un problema risolto nel software, dove si chiama controllo delle versioni e ogni cambiamento ha un autore, un tempo e una diff. È un problema irrisolto nella maggior parte delle fabbriche, dove si chiama controllo dei documenti e vive in un'unità condivisa con cartelle chiamate *finale*, *finale 2* e *finale davvero*.

Il contributo dell'agente qui è piccolo e assoluto. Rifiuta di stampare un documento la cui revisione non corrisponde all'ordine. Non avvisa. Rifiuta. Se l'ordine è stato rilasciato contro la revisione C e il file sul server è la revisione D, lo strumento restituisce un errore e l'errore va a una persona, perché la discrepanza è una decisione che deve essere presa da qualcuno: o l'ordine viene rilasciato di nuovo contro D, o D è sbagliata. Non esiste una terza opzione in cui la carta viene stampata e la questione viene rimandata all'officina, che è dove la questione è sempre stata rimandata, e dove è sempre stata risolta dalla persona con meno informazioni e più pressione.

Questo è un buon esempio di ciò che "l'agente possiede la decisione tra loro" significherà nel prossimo capitolo. La discrepanza di revisione non è un errore di dati e non è un errore di produzione. È una decisione su quale verità sia attuale, e il compito dell'agente è notarlo, fermarsi e metterlo davanti a una persona con le due versioni fianco a fianco. Un sistema che stampasse comunque sarebbe più veloce e peggiore.

## L'obiezione sul registro non letto

L'obiezione è la migliore che conosca, e mi è stata posta da un responsabile qualità che ha passato trent'anni a essere sottoposto a revisioni.

*Avete reso la firma economica. Questo è l'opposto di ciò a cui serve una firma. Un registro generato al momento dell'evento e firmato in quaranta secondi è un registro che nessuno ha letto. Il vecchio sistema era lento perché doveva essere lento: il ritardo era la revisione. Avete sostituito una firma lenta di una persona attenta con una firma veloce di una persona che sta facendo altre sei cose.*

Ha ragione sul fatto che una firma veloce può diventare un timbro di gomma, e l'ho visto accadere in aziende che hanno automatizzato l'instradamento e non la lettura. La firma veniva raccolta in un flusso di lavoro, il flusso di lavoro veniva misurato sul tempo di ciclo, e entro un anno la firma media durava undici secondi, che non è abbastanza tempo per leggere una pagina, figuriamoci quarantuno.

La risposta ha tre parti, e la prima è una regola di progettazione piuttosto che una tecnologia.

La prima è che lo schermo mostra la differenza, non il documento. Una persona che firma un registro di lotto non ha bisogno di leggere quarantuno pagine, la maggior parte delle quali sono dati che il sistema ha generato e controllato. Hanno bisogno di vedere ciò che è insolito: le tre deviazioni, i due valori fuori tendenza, la sostituzione del materiale, l'operatore che non era nella lista di qualificazione. Uno schermo di firma che presenta le eccezioni è uno schermo che può essere letto in quaranta secondi ed essere comunque una revisione, perché la revisione non è mai stata delle quarantuno pagine. Era delle quattro cose che non erano di routine.

La seconda è che il significato della firma è esplicito ed è scelto, non implicito. La Parte 11 richiede che il significato venga registrato, e la maggior parte dei sistemi lo registra come predefinito: *approvato*. Un design migliore fa scegliere al firmatario tra *revisionato e rilasciato*, *revisionato con le deviazioni notate* e *rifiutato in attesa di indagine*, e la scelta è un piccolo atto di giudizio che costa due secondi e non può essere fatta per errore. Una firma con un significato è una firma che è stata pensata, almeno una volta.

La terza è l'audit a campione di nuovo, e si applica ai documenti tanto quanto alle decisioni. Una volta al mese, il responsabile qualità estrae tre registri firmati a caso e li legge come se fosse l'auditor. Due volte all'anno trova qualcosa, e la scoperta non è che il firmatario è stato negligente. È che lo schermo delle eccezioni non ha mostrato la cosa che contava, che è un difetto di progettazione, e viene corretto, e la correzione viene registrata. L'audit è come una firma veloce rimane onesta.

C'è anche un residuo qui, e voglio nominarlo piuttosto che discuterlo via. Una firma è un momento di attenzione umana, e l'attenzione è finita, e più documenti produce uno stabilimento, meno attenzione riceve ciascuno. L'agente può ridurre il numero di documenti — non producendo quelli che nessuno legge, unendo il documento di trasporto e il certificato, rendendo la fattura una proiezione del documento di trasporto piuttosto che un atto separato — e quella riduzione vale più di qualsiasi quantità di ottimizzazione del flusso di lavoro. Il documento più economico è quello che non ha avuto bisogno di esistere. Il secondo più economico è quello che è esistito per quattro minuti ed è stato firmato da qualcuno che lo stava guardando.

## Dove va la carta

Il documento di trasporto per il camion del martedì ha lasciato lo stabilimento alle 16:05, firmato dal responsabile del magazzino, che lo ha firmato sul portellone con una penna presa in prestito dall'autista, perché la stampante si era inceppata di nuovo e Rosanna aveva stampato una copia in anticipo e l'aveva messa nella cartellina, che è il metodo che non ha mai fallito.

Questo è lo stato onesto della carta nella maggior parte degli stabilimenti: un ibrido, tenuto insieme da una persona con una cartellina e una buona memoria. L'agente non lo abolisce. Sposta il momento della generazione da nove ore dopo l'evento all'evento stesso, lega la firma al testo, rifiuta la revisione sbagliata e archivia il risultato dove l'auditor cercherà. Quello che resta è la parte che non può essere automatizzata, che è una persona che decide che la cosa è vera e ci mette il suo nome sopra.

E quando il documento è firmato, il camion parte, e il documento diventa un fatto nell'ERP, e l'ERP lo trasforma in una fattura, e la fattura diventa un pagamento, e il pagamento diventa il motivo per cui lo stabilimento apre lunedì. La carta non rimane nello stabilimento. Va al sistema che possiede il denaro, e quel sistema risponde con ordini, e gli ordini tornano giù alla linea come un programma.

Quella stretta di mano — documenti su, ordini giù, e un confine che entrambi i lati rispettano — è l'ultimo pezzo dell'anatomia, ed è il prossimo capitolo.
