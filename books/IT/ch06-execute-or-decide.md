# Capitolo 6 --- Eseguire o decidere

Un impianto che produce tappi di plastica per bottiglie è un luogo caldo e rumoroso alle 2:40 del mattino, con le luci abbassate. Le presse funzionano in fila, ciascuna che si chiude sul proprio stampo con un tonfo che senti nel pavimento prima di sentirlo, e l'aria sa di polipropilene caldo e della dolcezza leggera del granulato nelle tramogge. Un tappo impiega circa quattro secondi per nascere. Quarantotto nascono contemporaneamente, in uno stampo grande quanto una valigia, e cadono in una scatola con un suono simile alla grandine.

Alle 2:40 lo schermo della pressa dodici mostra una cella rossa. La cella è etichettata *cycle drift*, e significa che il tempo tra la chiusura dello stampo e l'apertura dello stampo è aumentato gradualmente per circa venti minuti, il che significa che il materiale fuso si sta addensando, il che significa che il filetto del tappo viene formato a una pressione che il processo non gradisce. L'operatore in reparto si chiama Gabriele, ha ventinove anni, ha tre presse da sorvegliare, e ha già visto questa cella prima. La guarda, guarda la scatola che si riempie di tappi, e fa la cosa che l'impianto gli ha insegnato a fare: cammina fino alla fine della fila per trovare il capo turno.

Il capo turno si chiama Elisa. È al telefono con il magazzino, perché un camion è arrivato al cancello sbagliato, e quando Gabriele la trova e le spiega, e lei torna giù per la fila a guardare l'andamento, sono passati undici minuti. Guardano lo schermo insieme. L'andamento sta ancora salendo. Elisa fa l'aritmetica che lo schermo non può fare: il cambio stampo è alle cinque, l'ordine è previsto per giovedì, fermare la pressa per un controllo costa circa quaranta minuti, e il drift potrebbe risolversi da solo, come è successo a settembre. Decidono di continuare a lavorare e controllare i tappi alla fine del turno.

Alle sette, il controllo qualità scopre che novecento tappi hanno un diametro del filetto al limite inferiore della banda di tolleranza. Non sono scarto, esattamente. Sono un lotto che un cliente potrebbe rifiutare, e l'impianto passerà la mattinata a decidere se spedirli con una nota di concessione. Elisa scrive l'episodio nel libro di turno, in tre righe, e le tre righe sono l'unica traccia che lascerà.

Duecento chilometri più in là, nello stesso gruppo, un impianto con le stesse presse, gli stessi stampi e lo stesso MES sta producendo lo stesso prodotto nella stessa notte. Alle 2:41 la sua pressa dodici mostra la stessa cella rossa, perché il modello dati è lo stesso e l'andamento è lo stesso. E alle 2:41 l'agente riduce il ciclo del tre percento, il che abbassa la pressione del materiale fuso al punto di iniezione, e mantiene quella regolazione per undici minuti, e osserva l'andamento appiattirsi, e alle 2:58 scrive una nota per il capo turno che arriva alle sei: pressa dodici, cycle drift, corretto rallentando del tre percento, quaranta tappi nel contenitore di concessione, ordine 4471 ancora per giovedì.

Nessuno viene svegliato. Nulla di drammatico accade. La differenza tra i due impianti è di novecento tappi e una mattinata di discussioni, e non è una differenza di intelligenza, perché entrambi i sistemi hanno visto la stessa cosa nello stesso momento. È una differenza in dove si trovavano il vedere e il fare.

## Five Rungs

Il vocabolario per questa differenza viene dalle automobili, e vale la pena prenderlo in prestito con attenzione perché è la tassonomia più chiara che qualcuno abbia costruito per il problema.

Nel 2014 una società di ingegneria, SAE International, pubblicò uno standard che classificava l'automazione della guida in sei livelli, dallo zero, dove l'essere umano fa tutto, al cinque, dove il veicolo fa tutto ovunque. I livelli sono stati rivisti nel 2021 e i dettagli sono stati dibattuti da allora, ma la forma della scala è ora di proprietà comune. Ciò che conta non sono le automobili. È che l'industria ha accettato una definizione di autonomia in cui la domanda non è *quanto può fare la macchina* ma *chi è responsabile quando lo fa*.

La stessa scala, con i pedali rimossi, descrive una fabbrica.

Al livello zero, il sistema esegue. Riceve un percorso e lo segue: questo ordine, questa macchina, questa sequenza, questo tempo standard. Questo è il MES tradizionale, e non è una critica. Eseguire un percorso correttamente, su scala di un impianto, è un risultato genuino, e i sistemi che lo fanno sono la ragione per cui una fabbrica moderna può promettere una data di consegna.

Al livello uno, il sistema raccomanda. Osserva l'impianto e propone: esegui l'8120 prima dell'8121, perché lo stampo è in ritardo. Una persona accetta o rifiuta. Gran parte dell'analisi venduta all'industria nell'ultimo decennio vive qui, ed è un luogo frustrante in cui vivere, perché una raccomandazione che arriva nel momento sbagliato è peggio di nessuna raccomandazione.

Al livello due, il sistema decide e riferisce. Agisce all'interno di un dominio ristretto e ben compreso, e dice a una persona cosa ha fatto dopo. La correzione alle 2:41 nel secondo impianto è livello due: una piccola azione, intrapresa senza chiedere, riferita prima che il capo turno si sia tolto il cappotto.

Al livello tre, il sistema decide all'interno di un'enveloppe, e l'enveloppe è negoziata in anticipo. Può agire in una gamma più ampia di situazioni, incluse quelle che nessuno ha previsto, purché l'azione rimanga entro i limiti: questa quantità di denaro, questo tempo, questo rischio per una promessa al cliente, nulla che tocchi la sicurezza. Fuori dai limiti si ferma e chiede. La persona non è nel loop; la persona è sul loop, osserva il loop piuttosto che girarlo.

Al livello quattro, il sistema possiede il risultato. Gestisce un processo dall'inizio alla fine, incluse le eccezioni, ed è misurato sul risultato piuttosto che sulla conformità. Una persona può ancora revocarlo, e la revoca è il punto: un'autorità che può essere tolta è diversa da un'autorità che non può essere tolta.

![Diagram](../../assets/diagrams/d06-autonomy-ladder.IT.svg)

Ho messo la scala nel libro perché rende visibile un fatto scomodo. La maggior parte delle fabbriche che si descrivono come automatizzate sono al livello zero o al livello uno, e quelle al livello due sono di solito al livello due in una singola funzione, come un allarme, mentre il resto dell'impianto funziona a zero. I gradini non sono un modello di maturità, in cui ci si aspetta che tutti arrivino in cima. Sono una descrizione di dove risiede l'autorità, e processi diversi meritano risposte diverse. Un forno probabilmente non dovrebbe mai essere al livello quattro. Un generatore di report non ha motivo di essere al livello uno.

## The Envelope

L'enveloppe è il documento più importante in una fabbrica gestita da agenti, e non è un'impostazione software. È una pagina, o un insieme di pagine, che un direttore di stabilimento firma, e dice quattro cose.

Dice cosa l'agente può fare senza chiedere. All'impianto dei tappi, questo è: regolare un tempo di ciclo fino al cinque percento, regolare un tempo di attesa fino al dieci percento, scartare fino a duecento pezzi senza una seconda firma, rieseguire gli ordini di lavoro entro la stessa settimana se nessuna promessa al cliente è interessata, e inviare un documento standard a un cliente.

Dice cosa l'agente può fare e deve riferire. Questo è: qualsiasi regolazione tra il cinque e l'otto percento, qualsiasi scarto tra duecento e mille pezzi, qualsiasi riesecuzione che tocchi una promessa entro una finestra di quattordici giorni. Queste azioni avvengono, e poi una persona le legge, e la lettura non è opzionale.

Dice cosa richiede una seconda chiave. Questo è: qualsiasi cambio alla data di consegna di un cliente, qualsiasi acquisto sopra i duemila euro, qualsiasi deviazione da un processo validato in un prodotto regolamentato, qualsiasi azione che influenzi un lotto già rilasciato al magazzino. Una seconda chiave significa una persona, nominata, con l'autorità di dire sì, e il registro mostra entrambi i nomi.

E dice cosa è proibito, assolutamente, in qualsiasi circostanza. Questo è: sovrascrivere un interblocco di sicurezza, disabilitare una protezione, far funzionare una macchina al di fuori dei suoi limiti operativi validati, rilasciare un lotto che ha fallito una specifica, e agire sui dati medici o personali di una persona. La lista dei proibiti è breve, ed è breve apposta. Una lunga lista di proibizioni è un segno che nessuno ha pensato all'enveloppe; è un modo di evitare la decisione proibendo tutto.

Le quattro dimensioni dell'enveloppe sono denaro, tempo, sicurezza e la promessa al cliente, e ogni clausola è una risposta a una di esse. Quanto può spendere? Quanto tempo può prendere, o dare via? Cosa può fare vicino a una persona? Cosa può fare a una promessa che l'azienda ha fatto a qualcuno all'esterno?

Scrivere l'enveloppe è difficile, ed è difficile in un modo che è buono per l'azienda. Costringe un team di gestione a dire, ad alta voce, cosa si fida effettivamente che i propri capi turno facciano, che è una domanda che la maggior parte degli impianti non ha mai risposto esplicitamente.

Ho partecipato a una di quelle riunioni all'impianto dei tappi, in una stanza con una lavagna bianca e una macchina del caffè che era stata chiamata a fare troppo. C'erano cinque persone: il responsabile operativo, il responsabile qualità, e i tre capi turno, che erano stati tolti dai turni notturni per il pomeriggio e non erano contenti. La domanda sulla lavagna era quanto scarto l'agente potesse accettare senza chiedere. Il responsabile operativo disse duecento pezzi, perché era quel numero nella procedura. Il primo capo turno disse cinquanta, perché nel suo turno uno stampo difettoso era di solito uno stampo difettoso e duecento erano molti tappi. Il secondo disse cinquecento, perché fermare una pressa per un controllo costava quaranta minuti e preferiva perdere cinquecento tappi piuttosto che quaranta minuti di un giovedì. Il terzo non disse nulla per un po', e poi disse che dipendeva dal cliente, e che la procedura non aveva mai fatto quella distinzione.

I quaranta minuti che seguirono valsero più del software. Alla fine di essi il responsabile operativo scoprì che i suoi tre capi turno avevano operato con tre soglie diverse per anni, che nessuna di esse corrispondeva alla procedura, e che la differenza non era mai apparsa in nessun report perché i report contavano lo scarto, non le decisioni. L'enveloppe che firmarono quel pomeriggio aveva una tabella con una colonna cliente, e la tabella veniva dai capi turno, non dal fornitore.

## Ten Functions

La tabella è l'argomento di questo capitolo in forma compressa. Confronta cosa fa un MES tradizionale con cosa fa un MES gestito da agenti, attraverso le dieci funzioni che occupano la maggior parte del tempo decisionale di un impianto. La colonna di destra non è una promessa per ogni impianto. È una descrizione di ciò che diventa possibile quando il sistema che sa è anche il sistema che agisce.

| Funzione | MES tradizionale | MES gestito da agenti |
|---|---|---|
| Pianificazione | Un piano a capacità finita, generato nottetempo o settimanalmente, poi congelato fino al prossimo ciclo | Un piano che viene ridisegnato quando la realtà non è d'accordo, con il costo di ogni cambiamento reso esplicito |
| Distribuzione | Ordini di lavoro in coda a una stazione o stampati per un vassoio | Una sequenza scelta contro lo stato attivo della linea, con la ragione data all'operatore |
| Qualità | Grafici SPC, blocchi, registri di deviazione e una riunione di disposition | Parametri correlati prima che il difetto appaia, un lotto bloccato in anticipo, prove allegate al rilascio |
| Manutenzione | Richieste di intervento, un calendario preventivo e un arretrato | Un intervento previsto inserito nel piano di produzione, con il pezzo ordinato e la finestra riservata |
| Tracciabilità | Una genealogia as-built che risponde a una query con un elenco di lotti | Una ricostruzione che risponde a una domanda in linguaggio e propone l'ambito di un richiamo |
| Documenti | Modelli, registri stampati e firme raccolte in seguito | Il registro, il certificato e la bolla di consegna generati al momento dell'evento, nel formato del cliente |
| ERP | Uno scambio notturno di ordini e conferme, riconciliato la mattina successiva | Un ciclo chiuso per evento, con differenze riconciliate ed eccezioni escalate con una raccomandazione |
| Voce | Niente. Un telefono sulla scrivania, risposto da chi è più vicino | Chiamate risposte ed effettuate, specifiche lette di nuovo, e la conversazione registrata come evento |
| Analisi | Dashboard e report che descrivono cosa è successo | Domande a cui si risponde in linguaggio, con l'azione proposta e il suo costo allegato |
| Eccezioni | Un allarme, una persona, una riunione e una nota nel libro di turno | Gestite dentro l'enveloppe, o escalate fuori di esso con una raccomandazione e una scadenza |

Leggi la colonna di destra dall'alto in basso e nota che non è un elenco di funzionalità. È un elenco di verbi: ridisegnare, scegliere, correlare, inserire, ricostruire, generare, chiudere, rispondere, proporre, gestire. Ciascuno di essi è qualcosa che l'impianto già fa, ogni giorno, a mano, a una velocità stabilita da quanto velocemente una persona può camminare.

## The Objection About the Machine

L'obiezione è quella che sento più spesso, ed è di solito detta sottovoce, da qualcuno con trent'anni di esperienza in fabbrica, dopo che la riunione è finita e le slide sono spente. *Non voglio che una macchina decida.*

Ho imparato a non discuterci, perché non è un'obiezione sulle macchine. È una dichiarazione sulla fiducia, e la fiducia si guadagna con le prove piuttosto che con l'architettura. Quindi lasciatemi provare a rispondere con le prove invece.

Il primo elemento di prova è che la fabbrica già delega. Delega a un programmatore, che è una persona che segue una regola scritta anni fa da qualcuno che non c'è più. Delega a un capo turno, che decide alle 2:45 con informazioni incomplete e un telefono in mano. Delega a un'abitudine: il modo in cui facciamo sempre il cambio stampo, la sequenza che usiamo sempre il giovedì, il fornitore che chiamiamo sempre. Nessuna di queste deleghe è scritta, nessuna di esse è verificabile, e tutte sono decisioni che l'impianto ha già affidato a qualcosa di diverso dalla persona nominalmente responsabile.

La domanda quindi non è se delegare. È se il delegato può spiegarsi, essere interrotto e essere ritenuto responsabile.

Un'abitudine non può spiegarsi. Una regola può spiegarsi solo nei termini in cui è stata scritta, che sono di solito obsoleti. Un capo turno può spiegarsi, e questo è precisamente il suo valore: può dirti perché l'ha fatto, può essere interrotta mentre lo sta facendo, e può essere ritenuta responsabile in seguito. Questo è lo standard che l'agente deve soddisfare, ed è uno standard più alto di quello che applichiamo al programma.

Il secondo elemento di prova riguarda l'alternativa. Quando il sistema non decide, la decisione non scompare. Si sposta alla persona con meno informazioni e meno tempo, che di solito è l'operatore in reparto alle 2:40 del mattino, che ora sta facendo un giudizio sulla pressione del materiale fuso con tre presse da sorvegliare e nessuna registrazione di cosa è successo l'ultima volta. Questa non è un'organizzazione più sicura. È un'organizzazione in cui il rischio è reale e la registrazione manca.

E il terzo elemento è l'enveloppe stessa. Una macchina che decide entro limiti scritti da un direttore di stabilimento, con un registro che una persona può leggere, e un interruttore che una persona può azionare, non è lo stesso tipo di cosa di una macchina che decide. È più simile a un nuovo dipendente con un periodo di prova e una descrizione del lavoro chiara. La paura che l'obiezione esprime è una paura di autorità non responsabile. La risposta non è trattenere l'autorità. È renderla responsabile, che è una cosa che sappiamo fare, perché lo facciamo con le persone.

C'è un vero rischio dall'altra parte, e voglio nominarlo perché è quello a cui l'obiezione punta effettivamente. Lisanne Bainbridge lo descrisse nel 1983: più un sistema automatizza, più l'essere umano è lasciato con il residuo, il raro, il caso più difficile, e meno pratica ha con esso. Un impianto che mette il suo agente al livello tre e le sue persone al livello zero non ha risolto il problema. Ha spostato la difficoltà nell'unico momento in cui una persona è più necessaria. La risposta, che il capitolo precedente ha sostenuto a lungo, è che l'essere umano mantiene l'enveloppe e l'eccezione, e gli vengono dati la prova e la spiegazione che mantengono viva l'abilità. L'agente prende il loop. La persona prende il confine.

## The Witness and the Supervisor

C'è una frase che ho usato in ogni riunione su questo argomento per tre anni, e la metterò qui perché è la versione più breve dell'argomento.

Il MES tradizionale è un testimone. L'agente è un supervisore.

Un testimone è prezioso e senza colpa. Ha visto cosa è successo, può essere chiamato a testimoniare, e nessuno si aspetta che sia intervenuto. Quando un lotto viene richiamato, il MES può dirti quali lotti sono coinvolti, e questo è un bene genuino, ed è il bene che gli ultimi trent'anni di software manifatturiero è stato costruito per offrire. Ma un testimone non può essere biasimato per ciò che ha visto. Se l'impianto ha eseguito la sequenza sbagliata e spedito i tappi sbagliati, il MES produrrà un registro perfetto dell'errore, e il registro sarà usato nella riunione in cui qualcun altro viene biasimato.

Un supervisore è un ruolo diverso. Un supervisore nota, decide, agisce e spiega. Un supervisore può essere interrotto, può essere annullato, e può sbagliare. Quando il turno va male, il supervisore è nella stanza dove viene posta la domanda, e la risposta deve essere specifica: cosa hai visto, cosa hai fatto, perché, e cosa faresti diversamente. È un ruolo scomodo, ed è il ruolo che la fabbrica ha sempre dato a una persona, ed è il ruolo che un sistema può ora ricoprire, male all'inizio e poi meglio, a patto che l'enveloppe sia scritta e il registro sia tenuto.

Il passaggio da testimone a supervisore è l'intera Industry 6.0, ed è più piccolo e più grande di quanto sembri. Più piccolo, perché nulla dell'impianto cambia: le presse, gli stampi, i tappi, i clienti sono tutti uguali. Più grande, perché la domanda *chi ha deciso questo* ha finalmente una risposta che non è un'alzata di spalle, e la risposta arriva con un tempo, una ragione e un nome.

All'impianto in Lombardia, la nota che l'agente ha lasciato per il capo turno alle sei era lunga undici righe. Diceva cosa aveva visto, cosa aveva fatto, cosa non aveva fatto, e cosa voleva che lei controllasse. Lei l'ha letta in circa un minuto, l'ha inizializzata, ed è andata a guardare la pressa dodici. Questa non è una rivoluzione. È un martedì, ed è il primo martedì in trent'anni in cui l'impianto sapeva alle 2:41 e agiva alle 2:41, e la registrazione di entrambi è sopravvissuta fino al mattino.

Per giudicare un supervisore, devi vedere il corpo: le mani, la memoria, la voce, la carta che produce, il modo in cui parla all'ERP. La Parte II apre quel corpo, pezzo per pezzo, cominciando con la stanza dove risiedono i suoi dati, che non è una stanza che qualcuno visita.
