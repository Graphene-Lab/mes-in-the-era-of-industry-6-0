# Capitolo 25 --- Il grafico che sa perché

"Perché lo scarto è aumentato a marzo?"

La domanda viene posta alle otto e un quarto di un martedì di aprile, nella cabina di vetro accanto alla linea di formatura, da Ilaria Bianchi, che dirige la qualità alla Vetreria Bosco da quattro anni e che la pone con la voce piatta di chi l'ha già fatta due volte e ha ricevuto due risposte diverse.

La prima risposta è arrivata dalla riunione di turno, ed era il cullet. È sempre il cullet. Da quando il processore della valle ha iniziato a inviare più vetro da contenitori e meno vetro piano, lo stabilimento ha imparato a sospettare della sala batch come un uomo con un ginocchio malato sospetta del tempo. La seconda risposta è arrivata dalla manutenzione, ed erano gli stampi, che sono vecchi, e di cui tutti concordano che dovrebbero essere sostituiti, e che non saranno sostituiti quest'anno perché un set costa 34.000 €.

Bianchi non crede a nessuna delle due, e ha un motivo: lo scarto non è aumentato nella sala batch. È aumentato su una sezione.

Lei digita la domanda come la direbbe a un collega, e la risposta impiega quaranta secondi, e la maggior parte di quei secondi è spesa a mostrare il suo lavoro.

La passeggiata va così. Scarto sulla sezione tre, a marzo, per codice di difetto. L'aumento maggiore non è in pietre o cordoni, che sono difetti di fusione, ma in controlli e crepe trovati al fine linea, in aumento di 1,3 punti. Questi difetti sono attribuiti all'articolo, e l'articolo è un bicchiere a parete sottile con uno spessore di 2,8 millimetri che lo stabilimento produce da gennaio. Il percorso dell'articolo lo porta attraverso la sezione tre e nessun'altra sezione, perché la sezione tre è l'unica attrezzata per la parete sottile. Il difetto inizia il sette marzo ed è piatto prima di allora. Il sei marzo c'è un ordine di lavoro di manutenzione sulla sezione tre: il circuito di raffreddamento dello stampo è stato pulito. L'ordine di lavoro è stato chiuso in quaranta minuti con la nota *completato, nessuna deviazione*. Il circuito ha un manometro e nessun misuratore di portata, quindi l'unica registrazione della portata è la posizione di una valvola che un tecnico ha impostato a occhio dopo la pulizia, e la posizione che ha impostato era inferiore del quattro per cento rispetto alla posizione che aveva avuto da quando la sezione è stata messa in servizio.

Tre candidati tornano con la risposta. L'evento di manutenzione, con una confidenza di 0,58. Il lotto di cullet, a 0,21, perché il rapporto è stato mantenuto a 39 per tutto il mese e il grafico può vedere che i registri del batch sono piatti. Un nuovo operatore al fine linea nella seconda settimana, a 0,06, che il grafico segnala come correlazione e rifiuta esplicitamente di chiamare causa, perché i difetti non seguono i suoi turni. E un resto di 0,15 per le cause che il grafico non può vedere.

Bianchi lo legge due volte e poi fa la cosa che conta, che non è accettarlo. Cammina fino alla sezione tre con un misuratore di portata preso in prestito dall'officina di manutenzione, e misura il circuito, e la portata è inferiore del quattro per cento, e rimane lì per un momento con lo strumento in mano provando la particolare soddisfazione di una persona il cui sospetto è stato confermato da un numero.

Lo scarto in aprile è dell'1,9 per cento. Nessuno nello stabilimento ricorda la riunione.

## La forma di una relazione

Un grafico non è un grafico. La parola è usata per entrambi, e la confusione costa agli stabilimenti un sacco di soldi, quindi vale la pena essere precisi.

Un grafico è un'immagine di un numero. Un grafico, nel senso che questo capitolo usa, è un insieme di cose e un insieme di connessioni tra di esse: nodi e archi. I nodi alla Vetreria Bosco sono ordini, articoli, lotti, materiali, macchine, sezioni, stampi, persone, turni, difetti, ordini di lavoro, documenti e clienti. Gli archi sono le relazioni: questo lotto è stato prodotto su questa sezione, da questo lotto di cullet, da questa squadra, sotto questa revisione di questa istruzione di lavoro, e ha prodotto questi difetti, che sono stati trovati da questo ispettore a questa stazione.

Il MES ha già la maggior parte di questi fatti, ed è la parte che sorprende le persone che non ne hanno mai aperto uno: i dati non mancavano mai. Ciò che mancava era la capacità di passare da un fatto all'altro senza che un essere umano portasse il filo. In un database relazionale i fatti stanno in tabelle, e unire tre tabelle è una query che qualcuno deve scrivere. In un grafico stanno come relazioni, e unirle è ciò che fa la struttura.

La gerarchia che lo stabilimento già ha, ISA-95, risponde a una domanda diversa. Ti dice dove appartiene una cosa: questa sezione fa parte di questa linea, che fa parte di questo sito, che fa parte di questa azienda. È un albero, e un albero è molto buono per la proprietà e molto cattivo per la causa, perché la causa non rispetta la proprietà. Il difetto è sulla sezione, il circuito di raffreddamento è stato pulito sotto un ordine di lavoro, l'ordine di lavoro cita una procedura, la procedura è stata rivista nel 2019, la revisione ha cambiato la posizione della valvola consigliata, e il tecnico che ha fatto la pulizia era stato formato sulla revisione del 2016. Ognuna di queste cose appartiene a un ramo diverso dell'albero. Il grafico è l'unica struttura in cui sono adiacenti.

![Diagram](../../assets/diagrams/d21-knowledge-graph.IT.svg)

La relazione che ha portato la risposta alla Vetreria Bosco non era quella interessante. Era un semplice arco tra un ordine di lavoro e una sezione, con una data, e il motivo per cui non era mai stata usata è che nessuno aveva mai avuto bisogno di fare una domanda che attraversasse qualità e manutenzione e tornasse indietro in meno di un giorno. Il responsabile qualità ha chiesto alla manutenzione, la manutenzione ha chiesto al tecnico, il tecnico ricordava di aver pulito il circuito ma non la valvola, e la risposta è morta nel corridoio tra due reparti distanti quaranta metri.

Un grafico è una memoria di relazioni, e le relazioni sono dove vivono le cause. Quella frase è l'intero argomento tecnico, e tutto il resto in questo capitolo è una conseguenza di essa.

L'industria ha un secondo nome per la stessa idea, applicata all'idraulica piuttosto che alla domanda. La chiama data fabric: un unico strato semantico sui sistemi che già esistono, in modo che lo storico, il MES, il sistema di manutenzione e l'ERP si presentino come un unico insieme di cose e un unico insieme di relazioni, invece di quattro vocabolari e una cartella di esportazioni. Il fabric non è un prodotto che installi e dimentichi. È l'accordo su come si chiama una cosa, mantenuto da qualcuno, che è il lavoro meno glamour dello stabilimento e quello che decide se tutto questo funziona.

## Il processo che non è stato scritto

La seconda cosa che il grafico contiene è il processo così come è effettivamente eseguito, che non è il processo nella procedura.

Questo è il lavoro che l'industria chiama process intelligence, e inizia con un registro degli eventi: ogni scansione, ogni firma, ogni avvio e arresto, con un timestamp e una persona allegata. Il registro esiste già, perché il MES lo scrive, e nessuno lo legge nel suo insieme, perché leggerlo nel suo insieme produce un diagramma con quattrocento caselle che nessun essere umano può usare.

Quando l'agente ha letto il registro alla Vetreria Bosco, ha scoperto che il processo così come eseguito ha il 38 per cento in più di passaggi rispetto al processo documentato. Parte di questo è spreco: una doppia scansione al pallettizzatore che un supervisore ha introdotto nel 2020 per catturare un errore di etichettatura e non ha mai rimosso; una pesatura manuale al fine linea che duplica una lettura della bilancia; una seconda firma su un documento che non ha richiesto due firme da un audit del 2018.

E parte di esso è l'opposto dello spreco. È la parte del processo che trasporta la qualità, fatta da persone che l'hanno inventata perché funzionava, e scritta da nessuna parte.

L'esempio più chiaro è l'ispettore del fine linea. La procedura dice: ispeziona il primo pallet dopo ogni cambio, campiona un bicchiere su cinquanta, registra il codice del difetto. Ciò che l'ispettore fa effettivamente, e ciò che il registro mostra come una piccola deviazione nella sequenza di scansione, è camminare per la lunghezza del lehr una volta all'ora e colpire il terzo rullo con una barra di ottone, ascoltando. Il rullo è quello che trasporta i bicchieri fuori dal tunnel di ricottura, e quando il suo cuscinetto inizia a cedere rallenta di pochi giri al minuto, e i bicchieri iniziano a deformarsi di una frazione di millimetro, e l'ispettore lo sente due giorni prima che lo strumento lo veda. Lo fa da undici anni. Non appare in nessuna procedura. Quando andrà in pensione, scomparirà, e lo stabilimento non saprà cosa ha perso fino alla prima settimana negativa.

Una mappa del processo che rimuove solo gli sprechi avrebbe cancellato quella camminata, perché una camminata senza una scansione alla fine sembra niente. Il grafico la mantiene, perché il grafico registra ciò che è accaduto piuttosto che ciò che sarebbe dovuto accadere, e la differenza tra questi due è dove vive la vera conoscenza di uno stabilimento.

## La domanda in una frase

Il terzo cambiamento è il più piccolo da descrivere e il più grande da vivere: lo stabilimento ha smesso di chiedere report e ha iniziato a fare domande.

Prima, il rituale era mensile. Qualcuno in ufficio eseguiva una query, la esportava, costruiva un file, formattava un grafico e lo presentava a una riunione dove i primi dieci minuti venivano spesi a stabilire cosa significassero i numeri e i successivi venti a discutere se fossero giusti. Il report era una destinazione. Era stato progettato una volta, per una domanda che qualcuno aveva nel 2019, e continuava a essere prodotto ogni mese perché esisteva.

Ora Bianchi fa una domanda in italiano, nella lingua che userebbe alla macchinetta del caffè, e ottiene una risposta con il suo percorso allegato. Non una dashboard: una pagina, con tre frasi in cima, un grafico che la domanda richiede, e un elenco di ciò che è stato controllato e trovato non importante. Se fa una domanda diversa giovedì, ottiene una pagina diversa, e la pagina viene buttata via, perché la pagina non era mai il punto. Il punto era la risposta, e la risposta era per una persona, in un giorno, su una decisione.

Questo è ciò che significa dire che una dashboard è un output e non una destinazione. Lo strumento di business intelligence che lo stabilimento possiede già, Power BI, è ancora nell'edificio, ed è ancora utile, ed è ora ciò a cui l'agente scrive quando qualcuno ha bisogno di una visualizzazione che verrà guardata ogni mattina per un mese. La differenza è chi la costruisce. Una visualizzazione che verrà usata quaranta volte all'anno vale un pomeriggio del tempo di un analista. Una visualizzazione che verrà usata una volta vale quattro secondi, e quattro secondi è ciò che ora costa.

La pagina generata ha una proprietà che il vecchio report non aveva, ed è il motivo per cui lo stabilimento si fida di essa: mostra la domanda a cui ha risposto. Se Bianchi chiede perché lo scarto è aumentato a marzo, la pagina dice *scarto, sezione tre, marzo, contro febbraio e contro lo stesso articolo in gennaio*, e se voleva qualcos'altro può vedere, nella prima riga, che ha chiesto qualcos'altro. Un report nasconde la sua domanda. Una risposta generata non può, perché la domanda è l'unica cosa che l'ha creata.

Alle dieci meno sei dello stesso martedì, l'ufficio vendite fa una domanda propria, ed è il tipo che una volta costava un giorno. Un cliente a Verona vuole sapere se i dodicimila bicchieri ordinati possono arrivare una settimana prima, perché l'apertura di un hotel è stata spostata. La vecchia strada è una telefonata allo stabilimento, una camminata fino alla cabina di vetro, uno sguardo al programma, una seconda telefonata, e una promessa fatta sulla base di ciò che il pianificatore può vedere su uno schermo. La nuova strada è una frase digitata in una casella, e la risposta torna in nove secondi con il percorso allegato: l'ordine può spostarsi di quattro giorni, non sette, perché la corsa ambra del ventiquattro è fissata dal cambio colore, e l'unico modo per guadagnare gli altri tre giorni è dividere la consegna, che il magazzino del cliente non accetterà perché ha un solo molo.

Il responsabile vendite lo legge, chiama il cliente, e dice quattro giorni. Non sa come lo stabilimento lo sappia. Non ha bisogno di saperlo. Ciò di cui ha bisogno è che la risposta sia arrivata con una ragione che può ripetere al telefono, e che la ragione sia la stessa che lo stabilimento darebbe se l'ingegnere del cliente richiamasse tra un'ora e facesse una domanda più difficile.

Questo è il significato pratico dell'accesso in linguaggio naturale a una fabbrica, ed è molto più noioso di quanto la frase suggerisca. Nessuno sta chattando con lo stabilimento. Un uomo sta facendo una domanda che ha sempre fatto, e ottenendo una risposta in secondi invece che in un giorno, e la risposta non è un paragrafo di prosa ma un percorso con numeri sopra.

## Due mappe

L'idea che una relazione possa essere una prova è più vecchia del software di un secolo e mezzo, ed è arrivata due volte nello stesso decennio, in due città, in due forme che sono ancora le due forme dell'argomento.

A Londra, alla fine dell'estate del 1854, un'epidemia di colera uccise più di cinquecento persone a Soho in dieci giorni. La teoria accettata era la miasma: malattia trasportata dall'aria cattiva. John Snow, un medico che aveva passato anni sulle proprietà anestetiche dell'etere e del cloroformio, non ci credeva, e fece qualcosa che un grafico fa: disegnò le relazioni. Segnò i morti su una mappa delle strade, e segnò le pompe, e i segni fecero una forma. I morti si concentravano attorno alla pompa di Broad Street, e si diradavano all'aumentare della distanza da essa, e dove non si diradavano, c'era una ragione. I lavoratori del birrificio di Broad Street furono in gran parte risparmiati, e il birrificio aveva il suo pozzo. Il ricovero di Poland Street aveva la sua pompa, e i suoi detenuti morivano a un tasso più basso. Una vedova a Hampstead morì, ed era stata appassionata del gusto dell'acqua di Broad Street e se la faceva portare.

Snow non fermò l'epidemia. La maniglia della pompa di Broad Street fu rimossa l'otto settembre, su istruzione del consiglio parrocchiale, e a quel punto l'epidemia era già in declino, e il declino è stato rivendicato da entrambe le parti da allora. Ciò che Snow fece fu diverso e più durevole: rese visibile una relazione, e fece pagare un prezzo alla spiegazione concorrente. La teoria della miasma non poteva dire perché il birrificio era stato risparmiato. La teoria dell'acqua poteva.

Sette anni prima, a Vienna, Ignaz Semmelweis aveva fatto la stessa cosa con una tabella invece di una mappa. All'Ospedale Generale, la prima clinica ostetrica, gestita da studenti di medicina che arrivavano al reparto dalla sala autoptica, aveva un tasso di mortalità per febbre puerperale diverse volte quello della seconda clinica, gestita da ostetriche. Semmelweis cercò la differenza, e la differenza non era l'aria, il sovraffollamento o il clima, perché erano gli stessi su entrambi i lati del corridoio. La differenza era ciò che gli studenti portavano sulle loro mani. Nel maggio 1847 ordinò loro di lavarsi con calce clorata, e la mortalità nella prima clinica scese dal circa 18 per cento di aprile al circa 1 per cento di agosto. Fu ignorato, poi contrastato, poi licenziato, e morì in un manicomio a quarantasette anni.

Entrambi gli uomini fecero la stessa cosa, ed è la cosa di cui tratta questo capitolo. Non raccolsero più dati. Collegarono i dati che avevano, lungo una relazione che nessuno aveva pensato di disegnare: una morte a una strada, una morte a un reparto, un reparto a una pratica. La relazione fu la scoperta.

## L'obiezione

L'obiezione è quella che ogni statistico nella stanza farà, e merita di essere fatta ad alta voce.

Un grafico ti troverà una storia. Dagli abbastanza archi e abbastanza tempo, e collegherà un aumento di scarto a un ordine di manutenzione, e anche alla fase della luna, e la connessione all'ordine di manutenzione sembrerà altrettanto convincente della connessione alla luna, perché entrambe sono linee tracciate tra due punti. Lo stabilimento agirà poi sulla storia, e la storia sarà sbagliata, e l'errore sarà più difficile da sradicare dell'ignoranza, perché avrà un diagramma.

Questo è l'argomento più forte contro tutto ciò che è in questo capitolo, e la risposta non è che il grafico sia attento. La risposta è che il grafico è tenuto a mostrare quattro cose ogni volta, e tre di esse non sono la risposta.

La prima è la confidenza, e non è un ornamento. Lo 0,58 accanto all'evento di manutenzione è una dichiarazione su quanta della varianza la relazione spiega, ed è calcolato, ed è talvolta sbagliato, ed è comunque meglio di una frase in una riunione che non porta alcun numero.

La seconda sono le alternative, classificate, con le loro stesse confidenze, in modo che chi legge possa vedere che il cullet è stato considerato e classificato a 0,21 piuttosto che ignorato. Una singola risposta è un'affermazione. Un elenco classificato è un'argomentazione.

La terza è il registro negativo: ciò che è stato controllato e trovato non importante. Umidità, lotto di sabbia, lehr, set di stampi, turni del nuovo operatore. Quell'elenco è la parte più preziosa della pagina e la parte che un report umano non contiene mai, perché un report umano descrive ciò che l'autore crede e non ciò che l'autore ha escluso.

La quarta è il requisito che ogni causa termini in un nodo su cui qualcuno possa agire. Una causa che termina in "il mercato" o "il tempo" non è una scoperta; è un'alzata di spalle con un grafico. L'evento di manutenzione termina in una valvola, e una valvola può essere impostata, e una procedura può essere corretta, e un misuratore di portata può essere acquistato per 1.400 €, che è ciò che lo stabilimento ha fatto in aprile.

Quella quarta proprietà ha un nome nell'industria, e il nome è analisi prescrittiva, che è una frase altisonante per la frase che viene dopo *perché*. La diagnosi non vale nulla da sola. Ciò che lo stabilimento ha acquistato in aprile non era la conoscenza che il flusso di raffreddamento era basso; erano quattro azioni con un prezzo e un responsabile, nell'ordine in cui dovrebbero essere intraprese, e l'ultima di esse era un ordine di acquisto che una persona ha firmato.

C'è un limite, ed è onesto dichiararlo. Il grafico conosce ciò che lo stabilimento ha registrato. Al confine dell'azienda diventa cieco: il forno del processore di cullet, l'impianto di lavaggio della cava di sabbia, il magazzino del cliente. Quando la causa vive là fuori, il grafico può solo dire che le variabili dello stabilimento non spiegano la varianza, e un resto di 0,15 che dice *non qui* è una risposta utile, e non è la stessa cosa di una risposta.

## Il percorso

I quaranta secondi di Bianchi hanno cambiato un'impostazione della valvola, una revisione della procedura e un ordine di acquisto, e lo scarto dello stabilimento in aprile è stato dell'1,9 per cento contro il 3,4 in marzo, che a 2.000 bicchieri all'ora sono circa 250.000 bicchieri all'anno che non vengono più fatti due volte.

Ma il numero non è il motivo per cui ho dedicato un capitolo a questo. Il motivo è la forma della domanda. Per trent'anni la fabbrica è stata in grado di rispondere a *cosa*, *quando* e *quanto*, e li ha risposti con una competenza che questo libro ha passato molto spazio ad ammirare. *Perché* era la domanda a cui non poteva rispondere, perché perché non è una colonna. È un percorso, e un percorso è fatto di relazioni, e le relazioni c'erano sempre, in undici sistemi, in attesa di qualcosa che potesse percorrerle.

Ciò che l'agente ha aggiunto non era intelligenza nel senso che intendono le brochure. Era la pazienza di percorrere un percorso di undici archi, in quaranta secondi, senza annoiarsi al quarto arco, e la disciplina di dire quanto era sicuro quando arrivava.

C'è un'altra cosa che il percorso ha prodotto, ed è la cosa che porta al prossimo capitolo. Quando Bianchi ha fatto la sua domanda, la risposta è arrivata su uno schermo in un ufficio, alle otto e un quarto, e lei l'ha letta con entrambe le mani libere, perché non teneva nulla. L'uomo che avrebbe potuto dirle la stessa cosa in undici secondi era in piedi alla sezione tre con una barra di ottone in mano, che colpiva il terzo rullo del lehr, ascoltando un cuscinetto, e indossava guanti.

Il grafico è invisibile. L'operatore deve vederlo, con entrambe le mani libere, in piedi davanti alla macchina che descrive.
