# Capitolo 29 --- Come una fabbrica diventa una fabbrica gestita da agenti

La prima settimana non costa nulla, ed è la cosa più importante di essa.

È l'otto gennaio, le otto meno dieci del mattino, e due ingegneri sono in piedi nel parcheggio della Vetreria Bosco con un taccuino di carta tra di loro. Nessun software è stato installato. Nessun server è stato ordinato. Il cloud privato che conterrà i dati non esiste ancora, e lo strumento che leggerà l'impianto non esiste ancora, e l'agente che deciderà non esiste ancora, e nessuna di queste cose è un problema, perché la prima settimana non riguarda nessuna di esse.

Il taccuino ha quattro colonne, disegnate a mano con un righello: l'ora, la decisione, chi l'ha presa, e quanto tempo è passato dal momento in cui l'informazione era disponibile al momento in cui qualcuno ha agito. La quarta colonna è quella che sarà vuota per gran parte della settimana, perché nessuno nell'impianto conosce la risposta e nessuno è mai stato interrogato.

I due ingegneri sono Tommaso Rea, che questo libro ha già incontrato, e una giovane donna dell'integratore di sistemi di Bergamo di nome Federica Nava. È stato detto loro di seguire l'impianto e scrivere ciò che vedono, e di non spiegare nulla a nessuno, e di non suggerire nulla, e di essere nell'edificio per il cambio turno alle sei del mattino e il cambio turno alle due del pomeriggio e il cambio turno alle dieci di sera.

Venerdì hanno 214 decisioni.

Sessantuno di esse sono la stessa decisione, presa sessantuno volte: il rapporto di rottame per il lotto successivo, che è nominalmente del 38 percento, che la casa di lotto aggiusta a occhio e per abitudine, e per cui nessuno ha mai scritto una regola perché tutti lo sanno. Diciannove delle 214 non hanno alcuna regola, nemmeno un'abitudine: vengono prese di volta in volta da chiunque si trovi lì, e la stessa persona le prende diversamente un martedì e un venerdì. Quarantaquattro di esse sono prese da persone che non hanno l'autorità di prenderle e vengono prese comunque, perché la persona con l'autorità è a casa.

E undici di esse non sono affatto decisioni. Sono l'assenza di una decisione: un numero che era noto, una domanda che non è mai stata fatta, un'azione che tutti hanno dato per scontato che qualcun altro avesse compiuto. Gli ingegneri le hanno scritte nel taccuino con un trattino nella terza colonna, e il trattino è il motivo per cui il progetto è stato approvato.

![Diagram](../../assets/diagrams/d23-ninety-days.IT.svg)

## La settimana che non installa nulla

Lo studio è la parte dei novanta giorni che tutti vogliono saltare, ed è l'unica parte che non può essere saltata, perché tutto ciò che segue è una conseguenza di ciò che trova.

Il metodo non è complicato. Segui l'impianto. Stai all'estremità fredda per un turno e scrivi ogni volta che qualcuno fa una scelta che cambia ciò che accade dopo. Lo fai su tre turni, perché il turno di notte prende decisioni diverse dal turno di giorno e la differenza non è in alcuna procedura. Chiedi, per ciascuna, tre domande: quali informazioni ti servivano, quando le hai avute, e quanto sarebbe costato se avessi sbagliato.

Alla fine della settimana hai un elenco, e l'elenco è il progetto. Non un documento dei requisiti, che è un elenco di ciò che qualcuno vorrebbe, ma un inventario delle decisioni, che è un elenco di ciò che l'impianto fa effettivamente. I due documenti non sono mai uguali, e il divario tra loro è dove la maggior parte del software per fabbriche ha fallito per trent'anni: il documento dei requisiti descrive l'impianto che l'acquirente immagina, e l'inventario descrive l'impianto che è in funzione.

L'inventario alla Vetreria Bosco aveva tre tipi di voce, e i tre tipi corrispondono alle tre cose che un agente può ricevere.

Il primo tipo è una decisione con una regola già nota e semplicemente non scritta. Il rapporto di rottame è uno. La regola esiste nella testa del caporeparto della casa di lotto, è giusta la maggior parte delle volte, e non è mai stata scritta perché scriverla significherebbe difenderla. Queste decisioni sono le più economiche da trasferire, perché l'impianto ha già concordato la risposta; non ha solo mai registrato l'accordo.

Il secondo tipo è una decisione con una regola scritta e sbagliata. La sequenza di cambio è una: la procedura dice che il set di stampi è pronto quando esce dal magazzino, e gli uomini che fanno il cambio sanno che un set che è stato in magazzino per una notte ha bisogno di venti minuti nel forno di preriscaldamento prima di poter essere usato, e la procedura non ha mai menzionato il forno perché il forno è stato installato nel 2011 e la procedura è stata scritta nel 2004. Una regola scritta e sbagliata è più pericolosa di una regola non scritta, perché ha autorità.

Il terzo tipo è una decisione senza alcuna regola, che viene presa da una persona, bene o male, ed è dove vive il vero giudizio dell'impianto. Queste sono le ultime da trasferire, e alcune non dovrebbero mai esserlo.

La settimana costa circa 9.000 euro, principalmente nel tempo di due persone, e produce un documento di undici pagine che l'impianto userà per tre anni. È il miglior ritorno sull'investimento in tutto il programma ed è la parte che un fornitore cercherà di comprimere in due giorni di workshop, perché un fornitore è pagato per il software e lo studio non è software.

## Una pagina

La seconda settimana produce lo strumento, e lo strumento è più piccolo di quanto chiunque si aspetti.

I dati dell'impianto sono già lì, in uno storico, nel MES, nel sistema di manutenzione, nell'ERP, e il compito dello strumento non è raccoglierli. Il compito dello strumento è esporre le venti o giù di lì cose che l'agente deve sapere e le sei cose che è autorizzato a fare, nella lingua dell'impianto, con i nomi dell'impianto. L'elenco delle capacità è un portafoglio, non una lista di controllo: l'impianto seleziona le venti che portano la sua forma di produzione e lascia il resto sullo scaffale, e la selezione è la strategia.

Le venti cose sono noiose: il tasso di trazione, le temperature delle zone, il rapporto di rottame del lotto corrente, l'articolo sulla linea, i tempi di ciclo delle stazioni, il piano di cambio per le prossime dodici ore, i set di stampi e il loro stato di preriscaldamento, gli ordini di lavoro di manutenzione aperti sulla linea, il tecnico di turno, le date dei clienti per gli ordini della prossima settimana. Le sei cose sono quelle che contano, e sono scritte su una pagina, e la pagina è la busta.

Le prime tre decisioni che l'agente è autorizzato a prendere sono su quella pagina, e sono le tre che lo studio ha trovato essere economiche, frequenti e reversibili.

La prima è il mantenimento del tasso di trazione. L'agente può ridurre il tasso di trazione fino all'otto percento per un massimo di quindici minuti quando una zona deriva, e non può toccare un bruciatore, e non può farlo più di due volte in un'ora senza una persona. La seconda è il cambio. L'agente può spostare un cambio fino a quattro ore, in entrambe le direzioni, se lo spostamento recupera tempo di linea e non rompe una data del cliente. La terza è il tecnico. L'agente può chiamare il tecnico di turno e autorizzare fino a 2.000 euro di lavoro, e deve lasciare un messaggio con un nome e un'ora se la chiamata non riceve risposta.

Tre decisioni, una pagina, e un paragrafo in fondo che dice ciò che l'agente non può mai fare, che è più lungo del resto della pagina. Nessuna gestione del bruciatore. Nessun interblocco di sicurezza. Nessun cambiamento a una ricetta validata. Nessuna spedizione. Nessuna promessa al cliente oltre la data già nell'ERP. Nessun denaro oltre 2.000 euro. Nessuna azione su un lotto che non è stato misurato da due strumenti, che è la clausola arrivata più tardi, a maggio, e a cui questo capitolo tornerà.

La pagina è firmata da Ferrero, dal proprietario e dai capi turno, ed è affissa nella teca di vetro, ed è l'unico documento del progetto che chiunque sul piano di produzione legge mai. Questa non è una critica agli altri documenti. È una regola di progettazione: se la busta non sta su una pagina, non è una busta, è una policy, e una policy è qualcosa a cui la gente annuisce.

## Ombra

La terza settimana è quella che cambia le menti, e le cambia non facendo nulla.

La modalità ombra è semplice da descrivere e difficile da vivere. L'agente riceve tutto, decide tutto ciò che è autorizzato a decidere, e scrive ciò che avrebbe fatto. Un essere umano poi fa il lavoro come al solito, senza guardare la risposta dell'agente fino alla fine del turno. Alla fine del turno, i due vengono confrontati.

Per tre settimane, nulla di ciò che l'agente decide ha alcun effetto. L'impianto funziona esattamente come prima. E ogni sera, alle dieci e mezza, Rea e Nava e Gatti siedono nella teca di vetro e leggono due colonne: ciò che l'impianto ha fatto, e ciò che l'agente avrebbe fatto.

La prima settimana produce 96 decisioni e 88 accordi. Gli otto disaccordi sono il documento per cui il progetto sarà ricordato, e il più prezioso di essi è il nono giorno.

L'agente propose di spostare il cambio di giovedì dalle due del pomeriggio alle undici e mezza, per recuperare i quaranta minuti persi a causa di una deriva mercoledì notte. Aveva ragione sul programma: lo spostamento recuperava il tempo e non rompeva una data del cliente, e l'aritmetica era pulita. Aveva torto sugli stampi. Il set per l'articolo in arrivo era uscito dal magazzino alle nove di quella mattina ed era ancora nel forno di preriscaldamento, e l'orario del forno era su un cartellino di carta legato alla culla, e il cartellino non era in nessun sistema, e l'agente non sapeva che il forno esistesse. Spostare il cambio alle undici e mezza avrebbe messo un set di stampi freddo sulla macchina, e un set di stampi freddo produce bicchieri con una giuntura che fallisce il calibro, e l'impianto lo avrebbe scoperto all'estremità fredda con 900 bicchieri già fatti.

Gatti disse no, nella riunione, in una frase: "Gli stampi non sono caldi."

La clausola che ne è uscita è la frase migliore nella busta: nessun cambio può essere programmato prima dell'orario del cartellino più venti minuti, e il cartellino viene scansionato. La clausola è costata una stampante per codici a barre e due giorni di tempo di un tecnico, e ha chiuso un buco che era aperto dal 2011, e nessuno ci era mai caduto dentro perché gli uomini che fanno il cambio avevano il forno nella testa.

È a questo che serve la modalità ombra. Non è un test dell'agente. È un test della registrazione dell'impianto stesso, condotto da un sistema che non si vergogna di fare la domanda che le persone sono troppo educate per fare, che è: dove è scritto?

## I due operatori

La sesta settimana è il pilota, e entro la dodicesima l'agente ha autorità sulle tre decisioni sulla pagina, e l'impianto ha due opinioni al riguardo, ed entrambe sono giuste.

Samuele Rota, che ha ventitré anni ed è all'impianto da quattro mesi, si fida completamente, e la sua fiducia è il tipo che dovrebbe preoccupare un direttore di stabilimento. Fa ciò che gli dicono i bicchieri e non controlla, perché i bicchieri non sono mai stati sbagliati nella sua esperienza, e la sua esperienza dura quattro mesi. È l'operatore che il fornitore metterà nel case study.

Elia Gatti, che è all'impianto da ventidue anni e che ha l'autorità di fermare la linea, non si fida, e la sua sfiducia è il tipo che un direttore di stabilimento dovrebbe custodire. Legge il log ogni mattina. Controlla il tasso di trazione contro la temperatura della zona a mano, due volte a settimana, senza una ragione che sappia articolare. Ha annullato l'agente undici volte in tre mesi, e nove delle undici annullazioni erano inutili, e lo sa, e continua ad annullare, e le due che erano necessarie sono il motivo per cui gli è permesso di continuare a farlo.

L'impianto ha bisogno di entrambi e li ha bisogno in quella proporzione: una persona che userà lo strumento alla sua velocità, e una persona che non ci crederà, e un log che registra entrambi. Un impianto con solo il primo è un impianto che sarà sorpreso. Un impianto con solo il secondo è un impianto che ha comprato una costosa dashboard.

Il change management è la parte difficile dei novanta giorni, ed è difficile per una ragione che nessun piano di progetto contiene. L'agente non minaccia il lavoro dell'operatore. Minaccia l'autorità informale del capo turno, e l'autorità informale è dove vive la vera conoscenza dell'impianto.

Un capo turno è la persona che sa che gli stampi hanno bisogno di venti minuti, che il rapporto di rottame dovrebbe essere 39 in un febbraio umido, che il tecnico arriverà alle sette meno dieci se gli dici che la linea sta funzionando. Quella conoscenza è la sua posizione, e non è scritta da nessuna parte, e un sistema che la scrive e agisce di conseguenza ha, in un modo piccolo e reale, preso qualcosa da lui. Non lo dirà, perché sembra piccolo, e non è piccolo.

La risposta non è rassicurarlo. La risposta è dargli la busta. Il capo turno è la persona che scrive la pagina, e la persona che può cambiarla, e la persona che viene chiamata quando l'agente vuole una seconda chiave. Non perde autorità a favore dell'agente; sale di un livello, dal prendere la decisione a fissare i termini in cui viene presa. Questa è una promozione, e deve essere descritta come tale, davanti al proprietario, altrimenti non sarà creduta.

La stessa idea ha cinquant'anni e viene dall'impianto che tutti citano e nessuno copia. Alla Toyota, nei decenni dopo la guerra, Taiichi Ohno costruì una linea dove qualsiasi operaio poteva tirare una corda e fermarla. La corda non era l'innovazione; l'innovazione era ciò che accadeva dopo, cioè che il caposquadra arrivava, il problema veniva risolto, e nessuno veniva biasimato. Una corda che ferma una linea e fa gridare contro chi tira è una corda che nessuno tira. L'andon funziona perché l'autorità di fermare è distribuita alla persona più vicina al problema e il supporto è garantito.

L'agente è un andon che tira da solo. Nota, ferma ciò che deve essere fermato, e chiama la persona il cui compito è venire. Ciò che non deve mai diventare è una corda che ferma la linea e lascia il capo turno a spiegarlo la mattina.

W. Edwards Deming, che insegnò ai giapponesi il controllo statistico dei processi nel 1950 e passò il resto della vita a dire ai manager americani che lo avevano frainteso, mise l'argomento in una frase che ogni direttore di stabilimento dovrebbe avere al muro: la stragrande maggioranza dei problemi appartiene al sistema, non alla persona. Un operaio non può risolvere un processo che è stato progettato per produrre il difetto. Se questo è vero, allora la decisione sistemica appartiene al sistema, e la persona è libera per la decisione che è genuinamente sua, che è quella che il sistema non ha mai visto prima.

## Tre frasi

La transizione ha un vocabolario, ed è lunga tre frasi, e l'impianto le attraversa in ordine.

La prima è: *cosa è in ritardo, e perché*. È una domanda, e non porta alcuna autorità. Chiunque può farla, e la risposta non costa nulla, e la risposta è la prima cosa che un impianto scopre di sé: non che le cose sono in ritardo, cosa che tutti sapevano, ma la ragione, che di solito non è la ragione della riunione. Alla Vetreria Bosco la prima risposta fu che il 61 percento dei ritardi proveniva da quattro decisioni, tutte nella casa di lotto, nessuna di esse sul percorso critico di cui l'impianto aveva discusso per due anni.

La seconda è: *cosa faresti*. È una proposta, e porta l'autorità di un'opinione. L'agente risponde con un'azione, una ragione, una fiducia e un costo, e l'umano decide. Questa è la frase del pilota, ed è la frase in cui la maggior parte degli impianti dovrebbe rimanere più a lungo di quanto vorrebbe, perché è dove l'impianto impara cosa sa l'agente e l'agente impara cosa l'impianto accetterà.

La terza è: *fallo e dimmelo*. È un'istruzione, e porta autorità. L'agente agisce, e riferisce, e il rapporto non è una cortesia; è il prezzo dell'autorità. Un impianto che dice *fallo* senza richiedere il *dimmi* non ha trasferito autorità, l'ha abbandonata.

Le tre frasi sono anche la scala del sesto capitolo, nell'unica forma che un direttore di stabilimento userà mai. L0 è un sistema che esegue. L1 è *cosa faresti*. L2 è *fallo e dimmelo*. L3 è *fallo dentro la busta e dimmi quando sei fuori*. L4 è un impianto che possiede l'esito, e quasi nessuno è lì, e quelli che dicono di esserci di solito hanno confuso un buon trimestre con un sistema.

L'obiezione a tutto questo è che novanta giorni è una finzione, e che un vero impianto ci mette due anni, e che il calendario è il tipo di cosa che un consulente mette in una proposta per far sembrare la prima fattura un progresso.

L'obiezione ha ragione sui due anni e torto sui novanta giorni, perché non sono la stessa cosa. Novanta giorni non è il tempo per cambiare una fabbrica. È il tempo per fare il primo trasferimento di autorità, e per renderlo abbastanza piccolo da poter essere invertito. Un programma che impiega due anni per raggiungere il suo primo trasferimento ha passato due anni senza prove, e un programma senza prove è un programma che sopravvive sulla fede dello sponsor, e gli sponsor cambiano lavoro.

C'è una qualificazione onesta. I novanta giorni presuppongono che l'impianto abbia dati: uno storico, un MES, un sistema di manutenzione, un ERP leggibile. Un impianto senza di essi ha bisogno di una fase zero, e la fase zero richiede tutto il tempo che serve, e nessun calendario dovrebbe fingere il contrario. Gli impianti in questo libro avevano tutti i dati. Ecco perché erano in questo libro.

## Giorno novanta

La revisione è l'otto aprile, nella sala riunioni accanto all'ufficio vendite, e dura due ore, e produce una pagina.

La latenza mediana delle decisioni è di quattro minuti, da tre ore e quaranta. Il tasso di scarto sull'articolo a parete sottile è dell'1,9 percento, dal 3,4. L'efficienza complessiva delle attrezzature è del 74,5 percento, dal 71,4, e il guadagno è quasi tutto in qualità e in prestazioni, e niente è in disponibilità, che è il numero che l'impianto aveva inseguito per due anni. Due cambi a settimana vengono spostati dall'agente, e l'impianto ha smesso di perdere i giovedì pomeriggio a causa loro. Il rapporto di rottame ha una regola scritta per la prima volta da quando l'impianto è stato costruito, e la regola è 39 in un mese umido e 41 in uno secco, e il caporeparto della casa di lotto l'ha scritta, ed è sua.

La pagina ha anche una colonna che l'impianto non si aspettava, che è l'elenco delle cose che non si sono mosse. Il forno è ancora il collo di bottiglia e lo sarà fino alla ricostruzione. Il pallettizzatore si ferma ancora due volte a settimana per un sensore che nessuno ha sostituito. Il cliente a Verona sta ancora aspettando una data che l'impianto non può promettere, perché la promessa dipende da un'azienda di trasporti che non condivide i suoi dati. E Gatti ancora annulla l'agente circa una volta a settimana, e la raccomandazione della revisione, per iscritto, è che dovrebbe continuare a farlo.

L'ultima riga della pagina è quella che Ferrero legge due volte. Dice che la busta è ora il documento dell'impianto e non del fornitore, che è stata modificata quattro volte in novanta giorni, e che le quattro modifiche sono la cosa più preziosa che il progetto ha prodotto, perché ciascuna è un luogo in cui l'impianto ha scoperto qualcosa di sé che stava facendo per abitudine.

La stanza si svuota. Ferrero resta per un momento con la pagina in mano, e le faccio la domanda che ho fatto in ogni impianto, che è cosa direbbe a un direttore di stabilimento che iniziasse lunedì.

Ci pensa più a lungo di quanto mi aspetti.

"Non iniziare con la tecnologia," dice. "Inizia con le quattro decisioni che prendi ogni giorno e non sai spiegare. Poi scopri chi le prende quando non ci sei."

I primi novanta giorni finiscono lì, con una pagina, quattro modifiche, e un capo turno che ancora annulla il sistema una volta a settimana e ha ragione due volte a stagione.

Un anno dopo, alle 6:38 del mattino, il telefono a muro sarà silenzioso, perché la chiamata che arrivava alle 6:40 ha già ricevuto risposta.
