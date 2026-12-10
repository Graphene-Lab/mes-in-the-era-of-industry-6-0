# Capitolo 24 --- Il Gemello e il Cosa Succederebbe

Il laptop è posato sull'angolo della scrivania nella scatola di vetro, e per undici minuti nessuno dice nulla.

Sono le due e venti di un martedì di ottobre, e la luce fuori è il bianco piatto di un pomeriggio nuvoloso. La linea corre a 1.940 pezzi all'ora, un numero che nessuno nella stanza sta guardando. Il ventilatore sull'armadietto dei documenti gira. La stampante scatta una volta, senza motivo, come fanno le stampanti.

Sullo schermo c'è una nuvola di cinquecento punti.

Chiara Ferrero tiene la tazza e se n'è dimenticata. Elia Gatti sta in piedi con la schiena alla finestra, perché in questo ufficio non si siede, e stando in piedi può guardare la linea sopra lo schermo. Io sono alla porta con il cappotto sul braccio, che è dove ho imparato a stare negli stabilimenti, perché un visitatore che si siede cambia la riunione.

I punti sono la risposta a una domanda arrivata via email lunedì e che, in uno stabilimento ordinario, sarebbe stata risolta con una riunione giovedì e una prova di produzione venerdì. Una catena di negozi di articoli per la casa con sede a Bologna vuole quarantamila bicchieri in una nuova misura, ventiquattro centilitri invece di trenta, in ambra invece che trasparenti, consegnati in tre settimane. Il direttore commerciale ha già detto di sì. È ciò che fanno i direttori commerciali. La domanda è se lo stabilimento può farlo, e allo stabilimento è stato chiesto di rispondere in un giorno.

Il modello che sta rispondendo non è stato comprato. È stato assemblato, in otto mesi, con cose che lo stabilimento già possedeva: l'elenco degli asset dal sistema di manutenzione, il percorso e il tempo di ciclo di ogni articolo dal MES, la curva di ricottura del lehr dal file di collaudo, l'inventario degli stampi, il pattern dei turni, il rapporto di rottame di ogni lotto per sei anni e la tariffa elettrica. È un modello della Vetreria Bosco, non una fotografia di essa. Non contiene vetro. Contiene i tempi, le temperature, le capacità e le code, e viene alimentato ogni notte con ciò che lo stabilimento ha effettivamente fatto, così che in un dato mattino la sua idea dello stabilimento è vecchia di un giorno invece che di un anno.

Undici minuti sono molto tempo in una stanza con un ventilatore.

I punti si risolvono. Ogni punto è uno dei cinquecento futuri, e gli assi sono la data di consegna in basso e il costo della settimana sul lato. La maggior parte dei punti è in un nodo stretto a sinistra. Una coda di essi si sposta verso destra, verso la fine del mese, e alcuni vanno oltre la parte superiore del grafico dove il costo smette di essere un numero e diventa una conversazione.

«Allora», dice Ferrero, «possiamo?»

«La maggior parte delle volte», dice l'ingegnere che lo ha costruito, il cui nome è Tommaso Rea e che è nello stabilimento da giugno. «Quattrocentododici dei cinquecento finiscono in tempo. Negli altri ottantotto, qualcosa deve cedere.»

«Cosa cede?»

«Il lehr. In settantanove degli ottantotto, è il lehr.»

Ed eccolo lì, in una frase, la cosa che la riunione di giovedì avrebbe trovato venerdì pomeriggio con tremila bicchieri già nel cumulo di rottame. La nuova misura non è un problema per il forno, a cui non importa in che forma la goccia di vetro venga soffiata. È un problema per il tunnel di ricottura, perché un bicchiere da ventiquattro centilitri ha una base più spessa di uno da trenta, per la semplice ragione che un bicchiere più piccolo ha bisogno di più peso sul fondo per stare in piedi, e una base più spessa deve essere raffreddata più lentamente altrimenti porta uno stress che si manifesta come una crepa tre giorni dopo in un magazzino a Bologna. Rallentare il nastro per ricotturarlo correttamente fa scendere il tetto del lehr da duemila a circa 1.860 pezzi all'ora. Non una catastrofe. Una tassa del sette percento su ogni ora in cui l'articolo viene prodotto.

La seconda cosa che il modello ha trovato è quella di cui nessuno aveva chiesto. La parte costosa dell'ordine non è la misura. È il colore. Passare dal trasparente all'ambra non è un cambio stampo di novanta minuti; sono cinque ore di spurgo del bacino di colata, perché il colore vive nel refrattario e nel vetro che vi si trova dentro, e ne esce lentamente, in un gradiente, per le prime quattro ore della nuova produzione. Cinque ore a duemila pezzi all'ora sono diecimila bicchieri di vetro di transizione che verranno venduti come scarti o rifusi. Il cliente paga quarantamila bicchieri e lo stabilimento ne produrrà cinquantamila per consegnarli.

Il modello ha messo entrambi i fatti nello stesso posto, che è l'unica cosa che a un modello sia mai stato chiesto di fare e la cosa in cui le riunioni sono peggiori.

## Il Modello e lo Specchio

La simulazione non è nuova. A Houston, nell'aprile del 1970, quando un serbatoio di ossigeno esplose sull'Apollo 13 e trasformò un atterraggio lunare in un salvataggio, le procedure che riportarono a casa l'equipaggio furono scritte a terra e provate nei simulatori prima di essere lette all'equipaggio. Il depuratore di anidride carbonica che doveva essere costruito con un tubo della tuta e un sacchetto di plastica fu costruito prima in un simulatore, da uomini con gli stessi materiali davanti a loro, e poi descritto, passo dopo passo, via radio. L'accensione che portò la nave intorno al lato nascosto della luna fu eseguita nel simulatore finché i numeri non smisero di muoversi. Nessuno la volò prima. Questo è a cosa serve una simulazione: è un posto dove sbagliare senza costi.

Ciò che è nuovo non è l'idea di un modello. È l'impianto idraulico.

Nel 2002, Michael Grieves, un ingegnere che lavorava sulla gestione del ciclo di vita del prodotto, descrisse quello che chiamò uno spazio speculare: una rappresentazione virtuale di un prodotto fisico, collegata ad esso, aggiornata da esso e usata per comprenderlo. L'idea rimase nel mondo del PLM per gran parte di un decennio, e poi la NASA la raccolse nelle sue roadmap tecnologiche intorno al 2010, dove la frase *digital twin* appare nel contesto di veicoli spaziali troppo lontani per essere ispezionati. Un gemello non è una simulazione che si esegue una volta nella fase di progettazione. È un modello che viene mantenuto vero dalla cosa che modella, continuamente, per tutto il tempo in cui la cosa esiste.

![Diagram](../../assets/diagrams/d20-twin-loop.IT.svg)


La differenza conta più di quanto sembri. Una simulazione risponde a una domanda su uno stabilimento che è stato progettato. Un gemello risponde a una domanda su uno stabilimento che è in funzione. La simulazione viene tarata al collaudo e poi lentamente diventa finzione, perché lo stabilimento cambia e il modello no: una pompa viene sostituita con una curva diversa, un nastro trasportatore viene accorciato, un set di stampi viene ritirato, un nuovo articolo viene introdotto con un tempo di ciclo che nessuno ha inserito. Il gemello viene alimentato, quindi deriva per un giorno e poi torna. La sua accuratezza non è una proprietà del modello. È una proprietà del ciclo.

Alla Vetreria Bosco il ciclo funziona di notte, quando lo stabilimento è tranqulo e lo storico può essere letto senza competere con la linea. Il modello ingerisce ciò che lo stabilimento ha fatto, lo confronta con ciò che il modello aveva previsto, e dove i due non concordano non si aggiusta silenziosamente. Segnala il disaccordo, perché un disaccordo tra uno stabilimento e il suo gemello è informazione: o lo stabilimento è cambiato e nessuno lo ha detto al modello, o il modello ha torto sullo stabilimento, ed entrambe sono cose che un direttore di stabilimento vuole sapere prima che un cliente chieda quarantamila bicchieri ambra.

Quella riconciliazione notturna è la parte meno glamour di tutto l'apparato, ed è la parte che decide se il gemello vale la pena di averlo. Un modello che è lasciato derivare verso qualunque cosa lo stabilimento abbia fatto ieri sarà d'accordo con lo stabilimento e non gli dirà nulla. Un modello che viene corretto a mano, una volta al trimestre, da un ingegnere che ha altro lavoro, avrà ragione sul trimestre scorso. Il gemello deve essere corretto dai dati e controllato da una persona, in quest'ordine, altrimenti diventa un documento in più che descrive uno stabilimento che non esiste più.

## Una Distribuzione, Non un Numero

La seconda cosa da capire sulla risposta è la sua forma.

Una persona a cui si chiede se lo stabilimento può fare l'ordine ti darà un numero, perché a una persona viene chiesto un impegno e un impegno è un punto. Sì, possiamo, entro il ventotto. Il modello ti dà una distribuzione, perché al modello non viene chiesto un impegno; viene chiesto cosa succederebbe, e cosa succederebbe dipende da cose che non sono ancora decise: se il processore di rottame consegna martedì o mercoledì, se la cintura del lehr mantiene la sua velocità, se la produzione ambra inizia alle sei di sera o alle dieci, se il cliente accetta una consegna parziale.

Quindi la risposta è cinquecento esecuzioni, e le esecuzioni differiscono nei valori delle cose che non sono ancora note, e l'output è una forma.

Ferrero guarda la coda e fa la domanda che fa un direttore di stabilimento, che non è "qual è la media" ma "qual è il peggior caso che non sia un disastro."

"Ottantotto su cinquecento è il diciassette percento. Com'è un'esecuzione negativa?"

"Da uno a tre giorni in ritardo, su circa sessanta di esse. Il resto sono peggiori: quattro giorni o più, e in undici di quelli perdi l'ordine interamente, perché la catena ha una promozione il cinque novembre e una consegna dopo non vale nulla per loro."

"E la causa in quelli negativi?"

"La stessa causa ogni volta. Il lehr. Il modello non trova un'esecuzione dove il lehr è a posto e l'ordine è in ritardo."

Questo è il momento in cui il gemello si guadagna il suo posto nella stanza, e non perché è intelligente. È perché converte una discussione di opinioni in una domanda su un meccanismo. Il direttore commerciale crede che lo stabilimento possa farlo perché lo stabilimento ha fatto cose più difficili. Il pianificatore della produzione crede che non possa perché il pianificatore ricorda settembre. Nessuno dei due sa che in questo particolare ordine il vincolo vincolante si è spostato dal forno, dove lo stabilimento ha passato vent'anni a costruire intuizione, a un tunnel di cui nessuno ha pensato da quando è stato installato.

Gatti, che non ha detto nulla per quindici minuti, fa la domanda pratica.

"E se facciamo girare l'ambra di notte e teniamo il trasparente nella misura piccola di giorno? Due articoli, un lehr."

L'ingegnere digita. I punti si riordinano. Quattrocentosessantuno finiscono in tempo. La coda si riduce della metà. E un nuovo costo appare nel modello che non c'era prima: due cambi stampo extra nella settimana, ciascuno di novanta minuti, ciascuno di tremila bicchieri di produzione persa, e un set di stampi che deve essere portato a temperatura due volte invece di una.

"Ecco," dice Gatti. "Quello è quello che mi sarei perso. L'avrei fatto di notte e avrei pensato di essere intelligente, e poi avrei perso giovedì a causa degli stampi."

Il modello non gli ha detto che aveva torto. Gli ha mostrato il prezzo di avere ragione, che è un servizio diverso e più utile.

## Il Golden Batch e il Meteo

C'è un lotto nella storia dello stabilimento che tutti ricordano e nessuno può riprodurre, e vale una sezione a sé perché è dove il gemello smette di essere uno strumento di pianificazione e diventa qualcosa di più vicino a un ricordo.

Nel febbraio 2019 lo stabilimento ha fatto un lotto, B-1874, che è uscito con un tasso di scarto dell'1,1 percento contro uno standard del 2,4. Non era un lotto piccolo e non era uno fortunato; è durato tre giorni e il numero ha tenuto. Il capoturno dell'epoca ha scritto nel libro di turno che il vetro "correva come olio," che è il tipo di frase che uno stabilimento conserva per trent'anni e non può usare.

L'agente è stato chiesto, in autunno, di scoprire cosa fosse diverso. Ha percorso il lotto attraverso il grafico di tutto ciò che era stato registrato su di esso: il rapporto di rottame, che era del 36,5 percento e inferiore a quello che lo stabilimento di solito usa; il tasso di trazione, che è stato al 98 percento per tutti e tre i giorni; il punto di regolazione della zona quattro, che era di 1.562 gradi e undici gradi al di sotto di dove si trova ora; l'umidità del lotto, che era dello 0,4 percento perché la sabbia era arrivata secca; l'umidità ambientale nella casa del lotto, che era del 31 percento perché era febbraio e le perdite del tetto erano congelate; e il fornitore della soda caustica, che era un'azienda in Toscana che ha chiuso nel 2021.

Sei condizioni. Quattro di esse sono decisioni che lo stabilimento può prendere lunedì mattina: il rapporto di rottame, il tasso di trazione, il punto di regolazione e l'umidità del lotto, che è una questione di quanto tempo la sabbia sta nell'essiccatoio. Due di esse non lo sono: il meteo di febbraio, e un fornitore che non esiste più.

La risposta dell'agente non è stata "rifare B-1874." È stata una tabella con sei righe e una colonna che diceva, per ciascuna, se lo stabilimento poteva riprodurla, e a quale costo. Quella risposta vale più del lotto, perché dice allo stabilimento che il settanta percento della sua migliore settimana è stata una decisione e il trenta percento è stata fortuna, e ferma la discussione che va avanti dal 2019 su se il libro di turno avesse ragione.

La tentazione, ed è forte, è prendere le quattro condizioni riproducibili e farne una regola: fare ogni lotto al 36,5 di rottame e 1.562 nella zona quattro. Il modello te lo permetterà, e il modello ti mostrerà cosa costa, perché il rapporto di rottame non è gratis: meno rottame significa più materiale prima, e il materiale prima è il secondo costo più grande nello stabilimento dopo l'energia. Il golden batch è un insegnante, non una ricetta. Quello che insegna è quali delle tue variabili contano davvero, e la risposta di solito non è quella su cui lo stabilimento ha discusso.

## La Stanza di Formazione

Alle quattro meno venti lo stesso modello sta facendo un lavoro diverso in una stanza accanto al magazzino degli stampi, e il lavoro è più economico e più difficile da contestare.

La stanza ha un visore su un tavolo, due controller, uno schermo e una sedia fissata al pavimento così che un uomo con il visore non cammini contro un muro. Nadir El Amrani ha ventiquattro anni ed è nello stabilimento da cinque settimane, e sta imparando a cambiare il termocoppia nel bacino di colata, che è un lavoro fatto all'estremità calda, su una macchina che è a millecinquecento gradi, in uno spazio dove un errore costa o una bruciatura o una settimana di vetro difettoso.

La procedura richiede circa quaranta minuti sul forno vero. Nel visore ne richiede venti, e può essere fatta male quattro volte senza che nessuno si faccia male. Il modello non gli mostra un video della procedura. Gli mostra il bacino di colata, alla temperatura che ha realmente, con lo schermo dove si trova realmente, e gli permette di allungare la mano per la chiave sbagliata e scoprire che la chiave sbagliata non entra, e mette il valore di coppia accanto al bullone nell'aria dove il suo occhio già si trova.

Rossi guarda la quarta esecuzione dalla porta con le braccia incrociate, e dopo dice l'unica cosa che conta.

"L'ha fatto nell'ordine giusto. L'ordine è la cosa. La coppia la imparerà."

Questo è tutto l'argomento per la formazione su un gemello piuttosto che su una macchina, e non riguarda il costo, sebbene il costo sia reale: un'ora di tempo del forno per la formazione è un'ora della vita dello stabilimento, e una sessione di formazione sul vero bacino di colata non può essere programmata quando la linea sta facendo ambra per Bologna. Riguarda il diritto di sbagliare. Un nuovo tecnico su un vero bacino di colata ha un tentativo e la mano di un supervisore sul polso. Nel modello ha quattro tentativi, e il quinto è quello che conta.

La stessa stanza, lo stesso modello, tre usi in un pomeriggio: una domanda sul mese prossimo, una domanda sul 2019, e una domanda su un uomo che è qui da cinque settimane. Un gemello non è uno schermo che mostra lo stabilimento. È lo stabilimento, in una forma a cui si può chiedere, e il chiedere è l'unica cosa che lo distingue da un disegno molto costoso.

## L'Obiezione

L'obiezione arriva, come di solito, dalla persona con più da perdere, e non è stupida.

"Abbiamo fatto questo nel 2005," dice Aldo Bosco. Ha settantun anni e viene ancora il martedì. "Un'azienda di Milano ci ha costruito un modello del forno. È costato centomilaquaranta euro ed è stato sbagliato entro un anno, e lo abbiamo usato due volte."

Ha ragione sul modello, e la ragione per cui era sbagliato è la ragione per cui questo potrebbe esserlo: un modello che non viene alimentato diventa un documento. Nel 2005 il modello del forno è stato tarato contro tre settimane di dati presi a mano, e poi lo stabilimento ha sostituito un termocoppia, cambiato due volte il fornitore di rottame, e ricostruito l'estremità di lavoro, e il modello ha continuato a prevedere un forno che aveva smesso di esistere. Non era un cattivo modello. Era uno non mantenuto, e un modello non mantenuto è peggio di nessun modello, perché viene citato nelle riunioni.

La seconda metà dell'obiezione riguarda il denaro, ed è più giusta di quanto sembri. Un gemello non è gratis. Il modello alla Vetreria Bosco è costato circa novantamila euro per essere costruito, la maggior parte negli otto mesi del tempo di un ingegnere, e costa circa quattordicimila euro all'anno per essere mantenuto e controllato. Per uno stabilimento con un fatturato di dieci milioni, è un numero reale, e deve essere difeso.

La difesa non sono gli undici minuti. Undici minuti è una bella cosa da guardare, e nessuno stabilimento ha mai pagato per una bella cosa da guardare. La difesa è il numero di domande che lo stabilimento fa con una prova di produzione perché non ha altro modo di rispondere. Alla Vetreria Bosco prima del gemello erano circa trenta all'anno: un nuovo articolo, un nuovo stampo, un cliente che vuole un imballaggio diverso, un cambiamento nella miscela di rottame. Ogni prova di produzione costa due cambi stampo e un giorno di tempo della linea, che sono 2.520 euro di produzione persa prima ancora di contare lo scarto della prova stessa, e ciascuna viene fatta sulla linea vera, al vero ritmo, con veri clienti in attesa. Trenta di queste all'anno sono 75.000 euro di tempo della linea spesi per imparare cose che un modello potrebbe dirti in undici minuti, e questo prima della prova che va male.

La risposta più profonda riguarda ciò che uno stabilimento sa. Chiedi a un direttore di stabilimento qual è il vincolo e te lo dirà, e avrà ragione sul vincolo che ha combattuto per due anni e torto su quello che si è spostato il mese scorso. Non è un fallimento di attenzione. È ciò che è uno stabilimento: un sistema di diecimila variabili in cui quello vincolante si sposta, e la conoscenza di dove si è spostato vive nelle persone che sono sul pavimento nell'ora in cui si sposta. Un gemello è un modo di fare una domanda allo stabilimento a cui non può rispondere dalla memoria, e la risposta è buona solo quanto la volontà dello stabilimento di mantenere il modello onesto.

## Undici Minuti

L'ordine è stato accettato, il giovedì, con una condizione che il cliente non ha visto e non ha avuto bisogno di vedere: la produzione ambra sarebbe iniziata la notte del ventiquattro, l'ordine trasparente per il fornitore di alberghi a Verona si sarebbe spostato di due giorni a destra, e il rapporto di rottame sarebbe stato tenuto a 39 per la settimana, che era il numero che Rossi e l'agente avevano concordato a maggio dopo la deriva della zona quattro.

La settimana ha funzionato a 1.930 all'ora, che è il 96,5 percento di un ritmo che lo stabilimento non può superare, e ha spedito il ventotto, e lo scarto sul nuovo articolo è stato del 2,6 percento contro un previsto 2,4. La previsione era sbagliata di due decimi di punto, e il modello lo ha detto nel suo rapporto notturno, e l'ingegnere ha passato una mattina a scoprire perché: il set di stampi per il ventiquattro centilitri era stato rielaborato nel 2021 e i suoi canali di raffreddamento erano del quattro percento più stretti del disegno. Nessuno aveva aggiornato il registro degli asset. Il modello è stato corretto, e il prossimo articolo che ha usato quel set di stampi è stato previsto correttamente.

Questo è ciò che gli undici minuti hanno effettivamente comprato: non la risposta a una domanda, ma la correzione di un registro, che sarà giusto per i prossimi cinque anni.

Un gemello non è una sfera di cristallo, e la tentazione di trattarlo come tale è il modo principale in cui questi progetti falliscono. Non ti dice cosa succederà. Ti dice cosa succederebbe sotto assunzioni che puoi ispezionare, e ti mostra a quali di quelle assunzioni la risposta è sensibile, e ti dice quando ha smesso di essere vero. Uno stabilimento che lo usa per evitare una prova di produzione lo sta usando bene. Uno stabilimento che lo usa per evitare una decisione lo ha frainteso, perché il modello correrà volentieri mille futuri in cui nessuno deve chiamare il cliente.

Ciò che il gemello non può fare è dirti perché il lehr è il vincolo. Conosce la curva di ricottura, la velocità del nastro e lo spessore della base. Non sa che la curva è stata impostata nel 2011 da un uomo che è andato in pensione, che l'ha impostata in modo conservativo a causa di un problema di crepe nel 2009 che si è rivelato essere un agente distaccante per stampi, e che lo stabilimento ha pagato una tassa del sette percento sugli articoli piccoli da allora per una ragione che non esiste più. Quella conoscenza non è nel modello e non è nel MES. È nelle relazioni tra una data, una persona, una decisione e un difetto, e l'unica struttura che tiene relazioni di quel tipo è un grafico.

Il gemello risponde al cosa succederebbe. Il grafico risponde al perché.

È lì che andiamo dopo.
