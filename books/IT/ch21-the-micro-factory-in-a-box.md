# Capitolo 21 --- La Micro-Fabbrica in una Scatola

Marta Crippa è in piedi dietro a un tavolo che ha costruito lei stessa, in un salone che sa di colla per moquette e vernice nuova, spiegando un cardine. Sono le 11:14 del secondo giorno del Salone del Mobile.

Il cardine è il motivo per cui è qui. È un cardine a scomparsa per un'anta da 22 millimetri, costa undici euro, ed è la differenza tra una cucina che si chiude con un suono e una cucina che si chiude con un rumore. L'acquirente di fronte a lei gestisce gli acquisti per un gruppo alberghiero di Bolzano, e ha quaranta stanze da arredare e un budget stabilito a marzo, e non è interessato al cardine. È interessato a sapere se lei può consegnare quaranta stanze entro novembre.

"Quaranta stanze sono quaranta cucine," dice lei. "Non quaranta cucine uguali. Quaranta scocche uguali con quaranta frontali diversi."

"E lei può farlo?"

"Posso farne quattro a settimana. Dieci settimane."

Lui scrive qualcosa sul retro del suo biglietto da visita. Dietro di loro, nello stand accanto, un'azienda che produce lampade sta suonando musica, e la musica sono le stesse quattro battute che suona dalle dieci, e Marta ha smesso di sentirla, che è una forma di resistenza.

Il suo telefono è nella tasca della giacca, in silenzioso, e alle 11:20 inizia a vibrare contro l'anca, e lei non lo tira fuori, perché l'acquirente è a metà frase e la frase riguarda la consegna. Vibra di nuovo alle 11:21. Alle 11:22 lo tira fuori, vede il nome, e dice: "Scusi. È il mio laboratorio."

Ivo Sala è l'operatore CNC di Legno Vivo, e ci lavora da nove anni, e dice quattro parole.

"L'asse Z è morta."

## Una Macchina, Sei Persone

Una micro-fabbrica è una fabbrica abbastanza piccola da essere il problema di una sola persona.

Legno Vivo ha sei dipendenti e circa 1,8 milioni di euro di fatturato, che guadagna realizzando cucine e mobili per architetti e, occasionalmente, per un gruppo alberghiero che vuole quaranta stanze. Ha due sedi: il laboratorio dietro casa di Marta, dove ci sono il router CNC e i banchi di assemblaggio, e un reparto di finitura a sei chilometri di distanza, in un capannone che apparteneva a un ebanista, dove avvengono la laccatura e l'impiallacciatura perché l'odore e il rischio di incendio non stanno bene accanto a una casa.

Il prodotto è su ordinazione e i lotti sono piccoli. Una cucina è un lotto. Una reception desk è un lotto. Una serie di quattordici tavoli per uno spazio di co-working è un ordine importante, e richiede una settimana. Niente è fatto a magazzino tranne le scocche standard, che vengono tagliate nelle settimane tranquille e conservate impilate, e anche quelle sono tagliate in tre misure invece che dieci perché tre misure coprono la maggior parte di ciò che chiedono gli architetti.

Il vincolo è il router. È una macchina a tre assi con un piano di 3,6 per 2 metri e un mandrino da 12 kilowatt, è costata 180.000 euro, ed è l'unica macchina in azienda che può tagliare un pannello sagomato. La sega può tagliare rettangoli. La bordatrice può bordarli. Il router taglia le curve, le rientranze, le sedi per i cardini, i passacavi e la forma di un'anta che non è un rettangolo, e senza di esso l'azienda può ancora fare scatole. Non può fare le cose che gli architetti comprano.

E l'azienda non ha un MES. Questa è la prima cosa da capire di questo capitolo, e non è una svista. Un MES, nel senso che questo libro ha usato la parola, costa più del router, richiede un anno per essere implementato e richiede qualcuno che lo gestisca. Un'azienda con sei persone non ha nessuno che lo gestisca. Marta è la proprietaria, la venditrice, la pianificatrice, l'acquirente e la persona che risponde al telefono quando chiama la banca, e non ha una persona di riserva, e non ha un anno di riserva.

Quello che ha invece è un abbonamento. Sei mesi fa ha iniziato a pagare 400 euro al mese per un sistema che risiede nel data center di qualcun altro e fa quattro cose: prende le richieste che arrivano via email e le trasforma in preventivi; prende gli ordini e li trasforma in una lista di taglio; mette la lista di taglio in una sequenza per il router e il reparto di finitura; e scrive i documenti — il preventivo, la conferma, il documento di trasporto, la lista di taglio per il banco. È configurato, non programmato: Marta ha costruito lei stessa la tabella delle tariffe in un pomeriggio, con il prezzo di un metro quadrato di ogni pannello, il costo di un'ora di router, il costo di un'ora di laccatura e un margine al di sotto del quale non è disposta a scendere.

Questo è ciò che il cluster architetturale di questo libro sembra quando è ridimensionato a sei persone. Il cloud non è una moda; è l'unico modo in cui un'azienda di queste dimensioni può avere un sistema, perché l'alternativa è un server in ufficio che nessuno fa il backup. La configurazione low-code non è una scorciatoia; è l'unico modo in cui il sistema può parlare il suo mestiere, perché le parole che contano nel suo laboratorio sono *melaminico*, *impiallacciato*, *bordo*, *direzione della fibra*, e nessun modello dati di un fornitore le ha mai contenute. E il supporto multi-sito non è una funzionalità enterprise; è la differenza tra una lista di taglio che sa che i pannelli devono andare al reparto di finitura giovedì e una lista di taglio che non lo sa.

La parte che paga l'abbonamento è il preventivo. Marta riceve tra quattro e nove richieste a settimana, da architetti, da uno showroom di cucine a Monza che le passa i lavori che non vuole, e dal sito web. Ogni richiesta è un disegno o una fotografia e una frase, e ognuna le richiedeva quaranta minuti per essere prezzata, di notte, dopo che il laboratorio aveva chiuso. Ora il sistema legge il disegno, estrae i pannelli e le operazioni, applica la tabella delle tariffe e produce un preventivo con la sua intestazione, e lei lo controlla e lo invia. Il controllo richiede sei minuti. La differenza tra quaranta minuti e sei, quattro volte a settimana, è la differenza tra una donna che ha una serata e una donna che non ce l'ha.

## L'Asse Z

Il codice di errore è sullo schermo del controllo del router, e Ivo Sala lo legge ad alta voce sopra il rumore del laboratorio, che alle 11:20 è il rumore di un aspiratore di polvere e di un mandrino che si spegne.

"Drive fault. Asse Z. Non fa il riferimento."

"L'hai resettato?"

"Due volte. Torna."

"Non toccarlo di nuovo. Arrivo."

Lei non sta arrivando. Questa è la decisione che prende nei quattro secondi dopo aver messo il telefono in tasca, in piedi dietro a un tavolo con un acquirente davanti e diecimila persone nel salone intorno, e vale la pena fermarsi su questo, perché è l'intero capitolo.

L'aritmetica vecchia è semplice ed è l'aritmetica che ogni proprietario in Italia fa. La fiera costa 4.000 euro — lo stand, le luci, i campioni, l'hotel, il parcheggio — e produce i lead dell'anno, vale a dire il lavoro per l'inverno. Un giorno alla fiera vale più di un giorno in laboratorio, e un giorno in laboratorio vale 7.200 euro. Quindi il proprietario non lascia la fiera. Il proprietario torna a casa alle nove, guida fino al laboratorio, guarda la macchina al buio, chiama il rivenditore la mattina e perde la serata. Quello che il proprietario non può fare è essere in entrambi i posti, e la macchina non si cura della fiera.

Il sistema sta già lavorando. Il controllo del router è sulla rete del laboratorio, e l'allarme è arrivato al sistema quattro secondi dopo essere arrivato al telefono di Ivo. Quando Marta ha salutato l'acquirente di Bolzano e si è diretta al bordo del salone dove il rumore è sopportabile, il sistema ha già fatto le prime tre cose.

Ha fermato il lavoro. Il lavoro 2407, una cucina per una villa a Cantù, è al 62 percento, il che significa che i pannelli della scocca sono tagliati e i frontali no. Ha segnato il lavoro come in attesa, non fallito, perché i pannelli sul piano sono buoni e un sistema che butta via pannelli buoni è un sistema che non è mai stato a un banco.

Ha guardato la settimana. Ci sono cinque lavori sul router tra ora e venerdì: 2407, la cucina; 2408, una reception desk per uno studio dentistico a Seregno; 2409, quattordici piani di tavolo per lo spazio di co-working a Milano; 2410, una parete libreria per una casa in Brianza; e 2411, un'anta di ricambio per un cliente che aspetta da giugno. Ha controllato cosa richiede ciascuno al router e cosa richiede al reparto di finitura, e ha scoperto che 2408 e 2409 sono rettangoli, il che significa che la sega può tagliarli e il router non deve farlo.

Ha controllato il pezzo. L'azionamento dell'asse Z è un servo azionamento che il rivenditore di Bologna tiene a magazzino, perché è lo stesso azionamento che si trova in tremila macchine di questo modello, e costa 2.380 euro e può essere su un corriere alle otto del mattino e in Brianza alle dieci. Ivo ne ha sostituito uno prima, nel 2021, e ci ha messo due ore e una chiamata al tecnico del rivenditore, e il sistema lo sa perché l'intervento è nella storia della macchina, che è l'unico tipo di memoria che rende possibile una previsione.

Poi fa le quattro cose che una persona avrebbe fatto, nell'ordine in cui una persona le avrebbe fatto, in circa nove minuti.

Ripianifica la settimana. Il router torna domani a mezzogiorno, se il corriere è puntuale, e la prima cosa che taglia è 2407, perché 2407 è l'unico lavoro la cui data ha una terza parte dietro di sé: la cucina è prevista alla villa venerdì, l'architetto ha un piastrellista prenotato per lunedì, e una cucina che arriva lunedì costa una giornata al piastrellista e la fiducia del cliente. La reception desk passa da giovedì mattina a giovedì pomeriggio, che è dentro la data promessa. I piani di tavolo vanno alla sega, che può tagliarli venerdì mattina mentre il router fa i frontali. La parete libreria passa alla settimana successiva, che è dentro la data promessa. L'anta passa a giovedì sera, che non è dentro la data promessa, e questa è una decisione che il sistema non è autorizzato a prendere, quindi la segnala.

Ordina il pezzo, e prenota il corriere, e mette entrambi sul conto con il rivenditore che Marta usa da sei anni, entro il limite che ha stabilito: 2.500 euro senza una chiamata. L'azionamento costa 2.380 euro.

Scrive i due messaggi. Il primo è per Ornella Ferri, l'architetto che ha ordinato la cucina di Cantù, e dice cosa è successo, cosa le costa (niente), qual è la nuova sequenza e a che ora venerdì la cucina sarà alla villa. Il secondo è per lo studio dentistico di Seregno, la cui reception desk si sposta di quattro ore, e dice la stessa cosa in forma più breve. Marta legge entrambi sul telefono, cambia una parola nel primo — non le piace la frase *ci scusiamo per il disagio*, e lo ha già detto — e li invia. Poi chiama Ferri lei stessa, perché una cucina che si è spostata di un giorno è una conversazione, e la conversazione è sua.

E fa preventivi per tre lavori. Ci sono tre richieste nella posta in arrivo della notte precedente: una reception desk per uno studio di fisioterapia, una serie di scaffali per una libreria a Lecco, e un tavolo per una sala riunioni. Il sistema ha prezzato tutti e tre dalla tabella delle tariffe e ha redatto tre preventivi, e sono seduti nella cartella delle bozze in attesa di lei.

Li legge in piedi, nel corridoio, con il pollice, e ne invia due e ne trattiene uno, perché il terzo è un tavolo con un piano di 3,4 metri in rovere massello e lei non crede al disegno: un piano così lungo in rovere massello si curverà, e vuole parlare con l'architetto prima di metterci un prezzo. Quel giudizio non è nella tabella delle tariffe e non lo sarà mai, e il sistema non finge il contrario. Mette il preventivo in una cartella chiamata *in attesa, necessita di una chiamata* e mette una nota sul suo schermo per lunedì.

Alle 12:40 è di nuovo allo stand, e l'acquirente di Bolzano torna con un collega, e parlano di quaranta stanze per un'ora.

Il resoconto del sistema della mattina è abbastanza breve da essere letto nel corridoio.

```
11:20:44  router: guasto azionamento asse Z; lavoro 2407 in attesa al 62 percento
11:21:10  settimana ripianificata: 2408 e 2409 alla sega; 2410 alla settimana 32
11:26:30  pezzo: azionamento a Bologna, EUR 2.380, corriere 10:00 giovedì
11:31:02  azione: 2407 primo al router al riavvio; slot di finitura ven 07:00
11:33:40  2411 anta: data a rischio di 1 giorno; segnalato, non deciso
11:38:20  preventivi: 3 richieste prezzate, 2 inviati, 1 in attesa per una chiamata
12:04:10  chiamate: Ferri dal proprietario, ven 15:00 concordato; messaggio Seregno inviato
```

Sette righe, e due di esse sono quelle che contano. La quinta è una decisione che il sistema si è rifiutato di prendere, perché una promessa a un cliente non è dentro la sua busta, e il rifiuto è ciò che rende il resto del registro affidabile. La settima registra chi ha fatto la chiamata, perché la voce al telefono deve essere quella del proprietario, e un sistema che dimentica questo è un sistema che un giorno dirà la cosa sbagliata a suo nome.

## Cosa avrebbe fatto il Registro

Un MES tradizionale non avrebbe fatto nulla, perché una micro-fabbrica non ne compra uno.

Non è uno scherzo a spese del software. È un fatto economico, ed è il motivo per cui questo capitolo è nel libro. Il MES è stato progettato per uno stabilimento con un responsabile della produzione, un responsabile qualità, un pianificatore della manutenzione e un reparto IT, e il suo prezzo riflette il costo di servirli. Un'azienda con sei persone non può comprare un sistema la cui implementazione costa più della sua macchina, e quindi non ne compra uno, e quindi l'intero apparato dell'Industria 4.0 — lo storico, la dashboard OEE, la tracciabilità, il motore di pianificazione — è stato, per la maggior parte delle aziende manifatturiere in Europa, qualcosa che accade ad altri.

Quello che la micro-fabbrica ha invece è il telefono del proprietario e un diario cartaceo. Il modo di guasto di quell'accordo è ben noto e non è stupidità. È che il proprietario è l'unico posto dove le informazioni si incontrano: il libro ordini, la macchina, il fornitore, il cliente, il corriere. Quando il proprietario è a una fiera, le informazioni smettono di incontrarsi. La macchina si rompe mercoledì e la decisione aspetta fino a mercoledì sera, e la decisione che aspetta è sempre la stessa: quale cliente deludere.

Quindi la sequenza senza un sistema è questa. Ivo chiama. Marta dice che sta arrivando, o dice che chiamerà il rivenditore, e in entrambi i casi le due ore successive sono passate al telefono invece che allo stand. Il rivenditore è chiuso per pranzo, o ha il pezzo ma non il corriere, o ha il corriere ma non il pezzo fino a lunedì. La cucina slitta, perché nessuno ha ripianificato la settimana e il router taglierà nell'ordine che dice il diario cartaceo, e il diario cartaceo dice la reception desk prima perché la reception desk è stata prenotata prima. All'architetto viene detto giovedì che venerdì non è possibile, e l'architetto ha un piastrellista, e il piastrellista ha un altro lavoro lunedì, e la cucina arriva martedì.

Il costo di questo non sono i 2.380 euro per l'azionamento. È un giorno di fiera, due lead che non sono stati seguiti, una cucina consegnata con tre giorni di ritardo, e una frase nella prossima conversazione dell'architetto con un cliente: *sono bravi, ma devi sollecitarli*.

E c'è un secondo costo più difficile da vedere, che è che il proprietario non ha mai una serata. I quaranta minuti per preventivo, quattro volte a settimana, sono centoquaranta minuti a settimana dell'unico tempo che ha, ed è il tempo in cui altrimenti avrebbe pensato all'azienda invece di lavorarci dentro. Questo è ciò che un sistema compra a un'azienda di queste dimensioni: non l'automazione di una decisione, ma il ritorno delle ore in cui le decisioni vengono prese.

## L'Aritmetica di un Mercoledì

I numeri in un'azienda di queste dimensioni sono piccoli, e sono gli unici numeri che il proprietario usa realmente.

1,8 milioni di euro di fatturato su circa 250 giorni lavorativi sono 7.200 euro al giorno, e in un laboratorio dove il materiale è un terzo del prezzo, l'affitto si paga che il router funzioni o no, e le sei persone sono in busta paga che la macchina tagli o no, la maggior parte di quel giorno è margine di contribuzione. Un giorno di fermo macchina quindi non è una perdita di profitto; è una perdita del giorno, che è peggio, perché i costi fissi continuano a correre mentre la produzione no.

La fiera costa 4.000 euro ed è il marketing più economico che l'azienda fa, perché i lead che produce in cinque giorni sono il lavoro per l'inverno. Ecco perché la decisione alle 11:20 conta: lasciare la fiera per stare in un laboratorio a guardare un asse morto costa 4.000 euro più i lead, e non ripara la macchina, perché il pezzo è a Bologna in ogni caso.

L'intervento costa 2.380 euro per l'azionamento e circa 300 euro per il corriere e la gestione del conto, e avviene in una finestra che sarebbe già stata un cambio produzione. La ripianificazione non costa nulla se non il pensiero, perché il pensiero è ciò che il sistema ha fatto mentre Marta salutava l'acquirente.

E la relazione che è stata protetta vale circa 90.000 euro in tre anni, che è quanto il lavoro dell'architetto è valso per Legno Vivo dal 2021: due cucine, una libreria, una reception desk e le referenze che sono arrivate con loro. Novantamila euro in tre anni sono trentamila all'anno, che sono quattro giorni di produzione del laboratorio, che è meno di una settimana. Questa è l'aritmetica che i proprietari portano nella testa e non scrivono mai: un cliente non vale un lavoro, un cliente vale qualche giorno all'anno per tutto il tempo che resta, e il costo di deluderlo si misura in anni, non in consegne.

L'abbonamento del sistema costa 4.800 euro all'anno. I tre preventivi che ha prezzato quel mercoledì, se due di essi vanno a buon fine, valgono circa 19.000 euro. Questo non è l'argomento per l'abbonamento, perché un abbonamento non è pagato da una buona settimana. L'argomento è che quel mercoledì è accaduto, e che il proprietario ne ha sentito parlare in un corridoio alla fiera e non ha dovuto andarsene.

## Il Router e il Distretto

La macchina al centro di questo capitolo è il motivo per cui la piccola fabbrica in questa parte d'Italia è ancora viva, e la sua storia è breve.

La Brianza, la striscia di campagna a nord di Milano, produce mobili dal Settecento, e verso la metà del Novecento era diventata la più densa concentrazione di ebanisti, produttori di sedie e tappezzieri d'Europa. Le aziende erano piccole e numerose, e lavoravano l'una per l'altra: un laboratorio con un buon tornio produceva gambe per quattro vicini, un laboratorio con una cabina di verniciatura laccava per sei. Il distretto non era un piano. Era un insieme di abitudini, e le abitudini erano l'infrastruttura.

Il Salone del Mobile è iniziato nel 1961, a Milano, e ha fatto qualcosa a quel distretto che nessuna politica industriale era riuscita a fare: ha messo il piccolo laboratorio davanti al mondo una volta all'anno, e ha fatto sì che i compratori del mondo passassero davanti allo stand del piccolo laboratorio. Un'azienda con sei persone e una buona idea poteva essere vista da un compratore di Chicago, e un'azienda con seicento persone poteva esserne messa in imbarazzo.

La macchina che ha reso tutto ciò sostenibile è stato il router CNC. Il controllo numerico è arrivato negli anni Cinquanta, negli stabilimenti aeronautici, con un nastro perforato e un budget che nessun ebanista poteva immaginare. È arrivato nella lavorazione del legno negli anni Settanta e nel piccolo laboratorio negli anni Novanta, e quando è arrivato, ha cambiato l'economia del lotto. Un'anta sagomata, una reception desk curva, un pannello con cento sedi per cardini: questi erano stati il lavoro di un uomo esperto con una sagoma e un giorno, e sono diventati il lavoro di una macchina con un file e un'ora. Ciò che la macchina non poteva fare era decidere cosa tagliare, in quale ordine, per quale cliente, a quale prezzo. Quella parte è rimasta alla persona, e la persona è rimasta con l'azienda, ed è per questo che l'azienda è rimasta piccola.

La micro-fabbrica non è quindi una nostalgia. È una forma di produzione con una base tecnica specifica: macchine flessibili ed economiche più giudizio esperto costoso, organizzato attorno a una persona che può tenere l'intero processo nella sua testa. Ciò che questo libro ha sostenuto, capitolo dopo capitolo, è che alla persona può ora essere dato un sistema che tenga le parti che non può, e che il sistema non deve essere un MES con la M maiuscola e un anno di consulenti. Può essere un abbonamento e una tabella delle tariffe e un router che segnala il proprio codice di errore.

Alle quattro del pomeriggio di venerdì la cucina è sul camion, e Ornella Ferri è alla villa con il piastrellista, e il piastrellista inizia lunedì. Marta è ancora alla fiera, al quinto giorno, e l'acquirente di Bolzano ha inviato un ordine d'acquisto per le prime quattro stanze.

Una micro-fabbrica scommette sulla flessibilità, e vince la scommessa essendo in grado di cambiare la settimana un mercoledì mattina senza chiudere il laboratorio. Un produttore conto terzi non può fare quella scommessa. Scommette sul rendimento, su una singola linea che corre a un singolo numero, e un decimo di percento è uno stipendio.
