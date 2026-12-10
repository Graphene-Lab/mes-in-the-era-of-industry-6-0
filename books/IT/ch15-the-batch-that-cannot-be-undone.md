# Capitolo 15 --- Il lotto che non può essere annullato

La sala reattori di Aurelia Farmaceutici è illuminata come una sala operatoria alle 2:40 di un giovedì mattina e non odora di nulla, che è il punto.

La sala ha quattro reattori, e non sono belli. R-3 è un recipiente rivestito in vetro alto quattro metri con una camicia intorno, un portello d'uomo in cima, un gruppo di valvole alla base e un piccolo pannello su un piedistallo accanto che mostra il numero di lotto, la temperatura della camicia, la temperatura del prodotto, la velocità dell'agitatore e una striscia di linee di tendenza che scorrono da destra a sinistra come il monitor di un paziente. Il pavimento è epossidico, le pareti sono lavabili fino a un'altezza di due metri, e la luce è bianca e uniforme e non ha ombre. La stanza è mantenuta a una pressione inferiore rispetto al corridoio, così che l'aria entri e nulla ne esca. Non c'è odore perché il recipiente è chiuso e l'aria è depurata, e l'assenza di odore è la cosa più costosa dell'edificio.

Ilaria Conti è l'operatore di R-3 stasera. Lavora ad Aurelia da nove anni e sui reattori da sei, e lavora come lavorano gli operatori esperti, il che significa che legge la tendenza più del numero. Alle 02:29 la tendenza, che è stata piatta a 61,4 per quaranta minuti, solleva la testa, e il pannello emette un allarme a due toni che tutti nell'edificio possono sentire attraverso una porta chiusa e che nessuno apprezza. Lei guarda il numero: 62,1 gradi. Il limite superiore nel master batch record è 62,0.

Il lotto è AB-2417, 2.400 chilogrammi di un intermedio che diventerà un iniettabile, e vale 380.000 euro solo in materiali, prima che qualcuno conti il tempo del reattore o le quattro settimane di programmazione che lo hanno portato lì. L'intervallo validato per il passaggio è da 58 a 62 gradi, stabilito da tre run di validazione nel 2021 e scritto nel master batch record in una tabella con un bordo intorno.

Conti fa ciò che dice la procedura. Prende il telefono sul piedistallo e chiama il capo turno, di nome Tomasi, che si trova nell'edificio dei servizi a duecento metri di distanza, perché il circuito dell'acqua refrigerata fa rumore da tutta la settimana e Tomasi ha dormito lì per ascoltarlo. Il telefono squilla sei volte e non risponde nessuno. Chiama di nuovo, e alle 02:40, al sesto squillo della seconda chiamata, lui risponde.

"R-3, otto decimi sopra, undici minuti," dice lei.

"Tienilo. Arrivo."

"È già tenuto," dice lei, e poi guarda il pannello correttamente per la prima volta dalle 02:29, e vede che è vero, e che non ha toccato nulla.

## La Ricetta e il Registro

Un impianto a lotti non produce cose. Produce quantità.

La distinzione sembra filosofica ed è interamente pratica. In una vetreria, un vetro difettoso può essere raccolto da un nastro trasportatore e gettato in un contenitore, e la linea continua a funzionare. In un reattore, il prodotto sono 2.400 chilogrammi di liquido in un recipiente, ed è tutto un'unica cosa. Non puoi selezionarlo. Non puoi estrarre la parte che era troppo calda. Se il materiale è sbagliato, il materiale è sbagliato, e le uniche domande rimaste sono se può essere reso giusto tornando indietro di un passaggio, o se deve essere distrutto, ed entrambe queste domande costano denaro in quantità abbastanza grandi da richiedere una riunione.

Il documento che governa il lotto è il master batch record: la ricetta scritta come insieme di istruzioni e insieme di parametri critici, con gli intervalli entro cui ogni parametro deve rimanere, i materiali e le loro quantità, le attrezzature, i punti di campionamento e i test. Per ogni lotto, il master viene copiato in un registro eseguito, e il registro eseguito viene compilato man mano che il lotto procede: chi ha aggiunto cosa, quando, a quale temperatura, con quale risultato. In un impianto cartaceo, quel registro è una raccoglitore che segue il lotto attraverso l'edificio ed è firmato a ogni passaggio. In un impianto come Aurelia, è elettronico, e la versione elettronica ha tre proprietà che quella cartacea non ha mai avuto. È contemporanea, perché i valori arrivano dagli strumenti piuttosto che da una penna. È completa, perché nulla può essere lasciato in bianco. Ed è immutabile, perché una volta firmata una voce, l'unico modo per cambiarla è aggiungere un'altra voce che dica cosa è stato cambiato e perché, con un nome e un timestamp allegati.

Quell'ultima proprietà è l'intero 21 CFR Parte 11, il regolamento americano del 1997 che dice cosa deve essere un registro elettronico se deve prendere il posto di un foglio firmato. La regola non riguarda il software. Riguarda l'aula di tribunale: un revisore, o un ispettore, o l'avvocato di un attore, deve essere in grado di guardare il registro e vedere non solo cosa è successo ma chi ha detto che è successo, quando, e se qualcuno lo ha toccato da allora. Un registro che può essere modificato silenziosamente non è un registro. È una bozza.

![Diagram](../../assets/diagrams/d15-batch-states.IT.svg)

Il diagramma della vita di un lotto è breve e spietato. Un lotto è in processo, e poi è o finito o in hold. Un hold non è una pausa; è un cambiamento di stato che toglie il materiale dal flusso e lo mette da qualche parte dove il processo non può raggiungerlo. Dal hold va in quarantena, che è un luogo fisico e uno status allo stesso tempo, e dalla quarantena va in revisione, dove una persona con un titolo decide se è rilasciato o rifiutato. Il rilascio lo invia avanti nel passaggio successivo. Il rifiuto lo invia alla distruzione, con un testimone e un certificato, perché un impianto farmaceutico non butta via le cose in silenzio.

Tra in processo e finito non c'è un ramo che dice *probabilmente va bene*. Questo è il design, ed è il motivo per cui l'industria è lenta, ed è il motivo per cui l'industria è fidata.

## Undici Minuti

Quello che è successo sullo schermo mentre Conti stava componendo il numero ha richiesto novanta secondi e ha prodotto quattro cose.

La prima è stata il hold. Alle 02:29:14 lo stato del lotto è cambiato da in processo a hold, e la valvola di scarico alla base di R-3 è stata bloccata a livello di controllo, il che significava che anche un comando manuale dal pannello sarebbe stato rifiutato. Il setpoint della camicia è sceso di tre gradi allo stesso tempo. Il blocco è la parte che conta. Uno stato su uno schermo è un'etichetta; una valvola bloccata è un fatto.

La seconda è stata l'analisi. Il sistema di gestione delle informazioni di laboratorio dell'impianto contiene i risultati di ogni campione, e c'era un campione in processo di AB-2417 preso alle 01:50, prima dell'escursione, che era tornato al 98,9 percento di purezza con impurità allo 0,11 percento. Quel risultato non era una prova che il lotto fosse buono, perché precedeva gli undici minuti. Ma era un forte prior, e cambiava la domanda da *questo materiale è distrutto* a *quanto ci sono costati undici minuti a otto decimi di grado*.

La terza è stata la genealogia. Due lotti a monte alimentavano AB-2417: il lotto di principio attivo API-3391 e il lotto di solvente SOL-7720. Entrambi erano stati rilasciati, entrambi avevano certificati, ed entrambi erano ora implicati in un'indagine che, nel peggiore dei casi, avrebbe dovuto raggiungere in avanti ogni lotto che aveva usato gli stessi due lotti. L'agente ha assemblato quella lista in meno di un minuto, che è il tipo di cosa che richiede tre giorni a un dipartimento qualità quando i collegamenti vivono in tre fogli di calcolo e uno di essi è sul laptop di qualcuno.

La quarta è stata la deviazione. Una deviazione è il registro formale di una partenza dal master batch record, e ha un numero, una descrizione, una causa principale, una valutazione dell'impatto sul prodotto e una destinazione. Alle 02:30:40 l'agente ha aperto DEV-1187 e ha scritto le prime quattro sezioni dai dati che aveva: cosa è successo, quando, per quanto tempo, contro quale limite, con quali materiali, con quale analisi. Ha lasciato la causa principale e la destinazione vuote, perché sono giudizi, e ha lasciato la linea di approvazione vuota, perché quella è una firma.

Poi, alle 03:20, chiama Marco Rinaldi. Aspetta fino alle tre e venti perché il lotto è in hold e bloccato, il laboratorio non aprirà prima delle sei, e una chiamata alle due e mezza non comprerebbe altro che un uomo sveglio al buio.

Rinaldi è il responsabile qualità, e fa questo da ventisei anni, e risponde al telefono alle 03:20 in cucina con la luce spenta, perché ha imparato a prendere queste chiamate in piedi e non ad accendere la luce finché non sa quanto è grave.

"Rinaldi."

"Buongiorno. Lotto AB-2417 su R-3, escursione di temperatura. Otto decimi di grado sopra il limite superiore per undici minuti, dalle 02:29 alle 02:40. Il lotto è in hold e la valvola è bloccata. L'analisi in processo alle 01:50 era novantanove virgola nove. I due lotti a monte sono API-3391 e SOL-7720, entrambi rilasciati. La deviazione è aperta come DEV-1187."

"Chi altro lo sa?"

"Tomasi è in viaggio verso la sala. Il direttore dello stabilimento non è stato chiamato. Il lotto non è nell'essiccatoio, e non ci andrà."

Rinaldi resta in piedi nella cucina buia per un momento. La distinzione che l'agente ha appena fatto --- il lotto non è nell'essiccatoio, e non ci andrà --- è la differenza tra un evento e una catastrofe, e lui la sente.

"Cosa vuoi da me?"

"Una decisione alle sette e un quarto. La procedura validata consente il riprocessamento tramite la via RP-4, che riporta il materiale al passaggio di cristallizzazione. L'alternativa è la distruzione. Ho redatto la valutazione dell'impatto e ho bisogno della tua firma, non della tua opinione alle tre del mattino."

"Sette e un quarto," dice Rinaldi, e riaggancia, e non torna a letto.

## Cosa il Registro di Lotto Avrebbe Detto

Un MES tradizionale avrebbe registrato l'escursione, e l'avrebbe registrata bene.

Alle 02:29 avrebbe scritto la temperatura nello storico, segnalato il limite e generato un allarme. Alle 02:29:30 avrebbe prodotto un registro di non conformità con il numero di lotto e il parametro. E poi, alle 02:30, avrebbe stampato un modulo di deviazione --- tre pagine, nel formato dell'impianto, con il numero di lotto compilato e il resto in bianco --- e avrebbe lasciato il lotto esattamente dov'era: in processo.

Questa è la frase che conta. In processo non è una decisione; è l'assenza di una. Il materiale rimane nel recipiente, il recipiente rimane occupato, e il lotto mantiene il suo posto nel flusso mentre un essere umano decide cosa sia. In un impianto con quattro reattori e una campagna programmata giorno per giorno, un lotto che rimane in processo è un reattore che non può essere usato, che è un lotto a valle che non può iniziare, che è una data di consegna al cliente che si sposta. Il lotto non è l'unica cosa in hold. Lo è l'impianto.

Quindi il lotto sarebbe rimasto lì. Conti avrebbe finito il turno alle sei e scritto un verbale di consegna. Tomasi sarebbe arrivato, avrebbe guardato la tendenza, chiamato il dipartimento qualità e lasciato un messaggio. Qualcuno del QA sarebbe venuto alle otto, avrebbe letto il documento, chiamato il laboratorio per l'analisi, scoperto che l'analisi era precedente all'escursione e ne avrebbe richiesta un'altra, e la seconda analisi sarebbe stata presa alle nove e risultata alle undici. La deviazione sarebbe stata scritta nel pomeriggio, a mano, dalla memoria, da una persona che ricostruiva undici minuti da una linea di tendenza e un appunto di turno. Il lotto a valle, programmato per lo stesso reattore a mezzogiorno, sarebbe stato spostato al giorno successivo, e la campagna sarebbe slittata di un giorno, e il cliente sarebbe stato informato venerdì.

Niente di questo è negligenza. Ogni passo è ciò che un'organizzazione attenta fa quando ha un registro e nessuna mano. Il MES avrebbe registrato l'escursione perfettamente, e il registro sarebbe stato esattamente ciò che il revisore voleva vedere, e sarebbe stato scritto da un impianto che aveva già perso sei ore e un giorno di campagna.

Ecco il log, così com'era alle sette e un quarto.

```
02:29:07  R-3 prodotto 62.1 C, limite 62.0; pendenza +0.07 C al min
02:29:14  AB-2417 in HOLD; valvola di scarico bloccata; setpoint camicia -3 C
02:29:31  LIMS analisi 01:50 98.9 percento; impurità 0.11 percento
02:30:02  genealogia: API-3391 e SOL-7720, entrambi rilasciati; lista forward costruita
02:30:40  DEV-1187 aperto; valutazione dell'impatto redatta; causa principale lasciata in bianco
02:40:12  picco 62.8 C, in discesa; 11 min sopra il limite; nessun avvio a valle
03:20:05  chiamata a QA Rinaldi, 4 min 10 s; decisione fissata per le 07:15
```

Sette righe, e sei di esse sono state scritte prima che un essere umano avesse finito di comporre il numero. La settima è la chiamata, e l'approvazione che è seguita alle 07:15 non è nel log, perché il log registra ciò che l'agente ha fatto, e la firma è ciò che l'uomo ha fatto.

L'obiezione è quella che ogni responsabile qualità solleva, ed è l'obiezione giusta. Un sistema che mette un lotto in hold è un sistema che ha deciso che il lotto è sospetto, e se si sbaglia, ha fermato un lotto da 380.000 euro per un falso allarme, e in un impianto con quattro reattori un falso allarme non è gratuito. E se il termocoppia sta derivando? E se l'escursione è un artefatto dello strumento, e l'agente ha appena messo in quarantena un lotto perfettamente buono e ha fatto perdere un giorno all'azienda?

La risposta è nella seconda e nella terza riga. Il hold è reversibile, ed è invertito da una persona con una firma, e l'analisi è ciò che dice alla persona se invertirlo. L'asimmetria è l'argomento: un hold che non avrebbe dovuto accadere costa ore, e un lotto che avrebbe dovuto essere messo in hold e non lo è stato costa un richiamo. Un impianto che sbaglia nella direzione della cautela perde tempo. Un impianto che sbaglia nell'altra direzione perde l'azienda. Qualsiasi sistema che decide nell'incertezza deve essere costruito per fallire nella direzione economica, e questa è una frase che appartiene alla busta, non al codice.

L'agente non sapeva cosa fosse la molecola. Sapeva un limite, una durata, un'analisi, due numeri di lotto e una via validata chiamata RP-4, e ha agito all'interno di una busta scritta: può mettere un lotto in hold e bloccare una valvola senza chiedere, perché un hold è reversibile; non può rilasciare un lotto, firmare una deviazione o autorizzare un riprocessamento, perché sono irreversibili o sono il nome di qualcuno. Tra le due, può redigere bozze. Redigere bozze è il lavoro che consuma le sei ore, e redigere bozze è la parte che non ha firma.

## L'Aritmetica di un Hold

Un hold costa denaro in due valute, e l'impianto sente di più la seconda.

La prima è l'occupazione. Un reattore ad Aurelia costa circa 9.000 euro all'ora per mantenerlo occupato, contando le utenze, la manodopera, il tempo di laboratorio, l'ammortamento e la programmazione che sposta. Il hold su AB-2417 è durato quattro ore e quarantasei minuti, dalle 02:29 alle 07:15, che sono 42.900 euro. Il percorso tradizionale, sei ore e un giorno di campagna, è più di 54.000 euro prima che qualcuno conti il lotto a valle che si è spostato.

La seconda valuta è il lotto stesso. Riprocessare 2.400 chilogrammi tramite la via RP-4 costa 22.000 euro, principalmente in solvente, energia e secondo passaggio attraverso la cristallizzazione. Distruggere il lotto costa 380.000 euro, che sono il materiale, il tempo del reattore, le quattro settimane di programmazione e l'allocazione al cliente che deve essere rinegoziata. Il divario tra questi due numeri è 358.000 euro, ed è il motivo per cui esiste la procedura validata: qualcuno, anni fa, ha condotto gli studi che hanno dimostrato che il materiale poteva tornare indietro di un passaggio e uscire giusto, e ha scritto la via, e la via è ora un documento che un impianto può usare alle tre del mattino.

E poi c'è il numero che rende il hold economico. Se AB-2417 fosse andato avanti, e nell'essiccatoio, e nelle fiale, e in una spedizione, e se l'escursione fosse stata trovata al prossimo audit invece che alle 02:40, il richiamo del prodotto finito avrebbe superato i 4 milioni di euro. Non il lotto: il prodotto fatto dal lotto, in ogni magazzino e ogni farmacia ospedaliera che lo aveva ricevuto, più l'indagine, più la notifica al regolatore, più la frase nel prossimo rapporto di ispezione che dice che i propri registri dell'azienda mostravano un'escursione su cui non aveva agito.

Quattro milioni contro quarantatremila. Questa è tutta l'aritmetica del capitolo, e non è nemmeno lontana.

## La Memoria di un Disastro

Il registro di lotto è un documento noioso, ed è noioso apposta, e il motivo è una bottiglia di elisir venduta negli Stati Uniti nel 1937.

L'elisir era sulfanilamide, un farmaco che era disponibile in compresse e polvere, sciolto in dietilenglicole così da poter essere venduto come un liquido gradevole per bambini. Il dietilenglicole è un solvente, ed è anche un veleno, e l'azienda che produceva l'elisir, una piccola ditta del Tennessee, lo testò per sapore, aspetto e fragranza. Non lo testò per tossicità, perché nel 1937 la legge non lo richiedeva. Quando le bottiglie furono recuperate, 107 persone erano morte, molte di loro bambini, e la reazione pubblica produsse il Federal Food, Drug, and Cosmetic Act del 1938, che richiedeva a un produttore di dimostrare che un farmaco fosse sicuro prima di venderlo, e che dava agli ispettori il diritto di entrare in una fabbrica e guardare i registri.

Ventiquattro anni dopo la lezione fu insegnata una seconda volta, in una chiave diversa. Il talidomide era stato venduto in Europa dalla fine degli anni Cinquanta come sedativo e come trattamento per la nausea mattutina, e causò gravi malformazioni in migliaia di bambini. Gli Stati Uniti furono risparmiati dal peggio, in gran parte perché un ufficiale medico della Food and Drug Administration, Frances Kelsey, continuava a chiedere più dati al produttore e non approvava la domanda. Nel 1961 il farmaco fu ritirato in Germania, e nel 1962 il Congresso americano approvò l'emendamento Kefauver-Harris, che richiedeva prova di efficacia oltre che di sicurezza, e consenso informato dai pazienti nei trial clinici.

La regolamentazione, in questo settore, è la memoria di un disastro. Il master batch record, la deviazione, il hold, la firma con nome e timestamp, la regola che un registro non può essere modificato senza lasciare traccia della modifica: nessuna di queste cose esiste perché qualcuno in un comitato amava la documentazione. Esistono perché centosette persone sono morte per un solvente che aveva un buon sapore, e perché un sedativo che aveva superato ogni test che la sua epoca sapeva eseguire ha danneggiato bambini che non erano ancora nati quando fu approvato.

Lo stabilimento di Latina funziona su quella memoria. L'intervallo validato da 58 a 62 gradi non è una preferenza; è il residuo di studi che hanno stabilito dove la molecola è stabile e dove inizia a degradarsi, e la fascia è stretta perché gli studi sono stati onesti sui margini. Gli undici minuti contano perché il registro di essi sopravviverà a tutti nell'edificio, e perché la domanda che un ispettore pone non è *avete avuto un'escursione* --- ogni stabilimento ha escursioni --- ma *cosa avete fatto quando ne avete avuta una, e chi ha deciso, e dov'è la carta*.

Alle 07:15 Rinaldi si sedette alla scrivania con la bozza sullo schermo. Lesse la valutazione dell'impatto due volte, cambiò una frase sull'intervallo di campionamento e firmò. La firma è elettronica, con un nome, un ruolo, un timestamp e un hash, ed è l'unica cosa in tutta la notte che la legge considera una decisione. Tutto ciò che è venuto prima era preparazione. L'agente aveva fatto la preparazione in quattro ore e quarantasei minuti, la maggior parte nei primi novanta secondi, e l'uomo aveva preso la decisione in undici minuti, che è la corretta divisione del lavoro e quella che l'industria ha cercato di raggiungere per trent'anni senza mai dirlo esplicitamente.

Il lotto tornò alla cristallizzazione alle 09:00. Il lotto a valle che era stato programmato per mezzogiorno prese il reattore alle nove, il che significò che la campagna non slittò, il che significò che il cliente in Germania non seppe nulla di tutto ciò. La deviazione fu chiusa undici giorni dopo con una causa principale che non aveva nulla a che fare con il reattore: una valvola della camicia incrostata che era stata lenta a modulare dalla finestra di manutenzione di marzo, e che un tecnico trovò perché la tendenza aveva una spalla, e perché l'agente aveva scritto la spalla.

Un lotto si misura in chilogrammi, e uno cattivo è un peso che o riprocessi o distruggi. Una macchina si misura in mesi: un contratto, una data di consegna, una clausola penale e un cliente che aspetta qualcosa che non è mai stato costruito prima.

Quattrocento chilometri a nord di Latina, a Bologna, un'azienda chiamata Bertolini Impianti sta costruendo una macchina di confezionamento per 9,4 milioni di euro, e ha novanta giorni per farlo, e una fonderia a Modena sta per essere in ritardo.
