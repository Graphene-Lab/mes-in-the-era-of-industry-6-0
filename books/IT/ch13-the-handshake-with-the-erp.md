# Capitolo 13 --- La stretta di mano con l'ERP

Paolo Valli è in piedi davanti allo schermo nell'ufficio sopra il negozio presso Officine Valli, a Brescia, con una tazza di caffè in una mano e una stampa nell'altra. Sono le 7:10 di un lunedì di novembre, e sta facendo ciò che i proprietari di officine meccaniche fanno il lunedì mattina: riconciliare storie che non concordano.

La prima storia è in Odoo. Ci sono nove ordini di produzione aperti, tre dei quali per lo stesso cliente, un costruttore di forni industriali a Parma. La seconda storia è sulla stampa, che è una lista di prelievo del venerdì pomeriggio, e dice che la sede del cuscinetto per il lavoro 4471 è stata ricevuta e messa a posto. La terza storia è sullo scaffale, dove ci sono dodici sedi del cuscinetto e la lista di prelievo dice quaranta, e la discrepanza non è un mistero: la ricevuta è stata contabilizzata venerdì alle 16:40, quando è arrivato il camion, e il materiale era ancora sul pallet vicino alla porta perché il carrellista era andato a casa.

In questo, una quarta storia arriva via email alle 7:12. Il cliente di Parma ha spostato una data di consegna in avanti di una settimana, perché una linea nel loro stesso stabilimento è stata ritardata e hanno bisogno del pattino prima di quanto pensassero. L'email è educata e non è una richiesta.

E una quinta storia è già in Odoo, inserita venerdì dal tecnico di manutenzione: il centro di lavoro a cinque assi è prenotato per un servizio al mandrino giovedì dalle otto alle due.

Cinque storie, nessuna falsa, e un uomo con una tazza di caffè. Questa è la condizione ordinaria del confine tra l'ERP e lo stabilimento, ed è stata la condizione ordinaria da quando il primo sistema MRP ha stampato il suo primo rapporto di eccezioni negli anni '70.

L'agente legge tutte e cinque in circa quattro secondi, perché quattro di esse sono nello stesso database e la quinta è un'email che è stata analizzata in una richiesta di modifica. Poi fa ciò che una persona fa con una lavagna bianca e un telefono, e lo fa in una forma che Paolo può controllare.

Propone una nuova sequenza. Il lavoro 4471 si sposta a mercoledì, il che è possibile perché le sedi del cuscinetto possono essere messe a posto entro le nove e il centro a cinque assi è libero fino a giovedì. Il lavoro 4468, che doveva funzionare sul centro a cinque assi giovedì mattina, si sposta sul centro a tre assi, perché la sua tolleranza lo consente e l'attrezzaggio è già caricato. Il lavoro 4473, che è quello di cui il cliente di Parma non ha chiesto, slitta di due giorni, e l'agente lo dice esplicitamente, con il nome del cliente e la clausola penale, perché una proposta che nasconde il suo costo non è una proposta.

Poi fa qualcosa che ho imparato a considerare come il segno di un sistema costruito correttamente. Dice ciò che non può decidere. Lo slittamento del 4473 tocca una promessa all'interno della finestra di quattordici giorni, e la busta di Officine Valli dice che una promessa entro quattordici giorni appartiene a Paolo. Quindi l'agente propone, prezza lo slittamento a quattrocento euro di buona volontà e una telefonata, e aspetta.

Paolo legge la proposta per circa novanta secondi. Accetta le prime due mosse, rifiuta la terza, e digita una ragione: il cliente del 4473 è quello che paga a trenta giorni e non si lamenta mai, e Paolo preferirebbe assorbire due giorni di straordinario piuttosto che fare quella chiamata. Il rifiuto viene registrato con il suo nome e la sua ragione, e la prossima volta che l'agente vedrà un conflitto simile saprà che questo cliente merita di essere protetto.

Questa è la stretta di mano. Non un tubo, non un batch notturno, non una specifica di interfaccia in un raccoglitore. Una proposta, un costo, una decisione e un registro.

## Cosa Odoo ha realmente

L'ERP in questa scena è Odoo, fondato nel 2005 da Fabien Pinckaers, nato sotto un altro nome, e che ha passato vent'anni a diventare l'ERP che i piccoli e medi produttori installano effettivamente. È open source nella sua edizione community e modulare in un modo che conta per questo capitolo: le funzioni di produzione non sono un monolite ma un insieme di app che possono essere installate insieme o separatamente.

Il cuore è l'app Manufacturing, ed è organizzata attorno agli oggetti che un'officina usa effettivamente. Un ordine di produzione è l'istruzione per realizzare una quantità di un prodotto entro una data, ed è l'unità da cui tutto dipende. Una distinta base è l'elenco di componenti e operazioni che l'ordine consuma, e Odoo le supporta a diversi livelli, inclusi i kit che vengono assemblati alla consegna piuttosto che in officina. Un centro di lavoro è una risorsa con una capacità e un costo, e un ordine di lavoro è un'operazione di un ordine di produzione assegnata a un centro di lavoro, con una durata e una sequenza. L'app Shop Floor è la visualizzazione su tablet di quegli ordini di lavoro, dove un operatore registra un inizio, una pausa, una quantità e uno scarto, e dove avviene il tracciamento del tempo. Il Master Production Schedule è il piano approssimativo che sta sopra gli ordini e risponde alla domanda di quanto di cosa, in quale settimana.

Intorno al cuore, altre quattro app contano qui. Quality ha punti di controllo, controlli di qualità e avvisi di qualità: un punto di controllo è un passo del processo in cui deve avvenire un controllo, un controllo è la misurazione, e un avviso è ciò che il sistema fa quando la misurazione fallisce. Maintenance tiene il piano preventivo e le richieste, che è da dove è venuto il servizio al mandrino di giovedì. PLM tiene il lato ingegneristico, con ordini di modifica ingegneristica che collegano una revisione di un disegno al prodotto e alla distinta base. E Barcode è l'app che trasforma uno scanner portatile in un'interfaccia, che in un'officina meccanica è spesso la differenza tra un registro che esiste e un registro scritto su un cartoncino alla fine del turno.

Altre due cose appartengono a questo elenco, e una di esse è un piccolo scherzo che Odoo fa all'intero settore. La prima è la IoT box, un piccolo dispositivo che collega macchine e bilance a Odoo, e che la documentazione di Odoo stesso archivia sotto la voce MES. Non è un'affermazione che Odoo sia un sistema di esecuzione della produzione nel senso di questo libro. È un'ammissione che il confine è dove si trova il lavoro, e che un'azienda che vende un ERP alla fine verrà chiamata a raggiungere la macchina, e lo farà con una scatola.

La seconda è che tutto questo è un unico database, ed è il fatto che rende possibile la stretta di mano. L'ordine, la distinta base, il centro di lavoro, la finestra di manutenzione, le scorte, il costo e il cliente sono nelle stesse tabelle, e gli eventi dello stabilimento possono essere uniti a esse senza un progetto di integrazione. Quando l'agente propone di spostare il lavoro 4471 a mercoledì, non sta riconciliando due sistemi. Sta leggendo un sistema e uno scaffale.

## Giù e Su

L'interfaccia tra l'ERP e lo stabilimento ha un vocabolario, e il vocabolario è più vecchio della maggior parte del software che lo utilizza.

ISA-95, pubblicato nel 2000 e standardizzato a livello internazionale come IEC 62264, definisce gli oggetti che attraversano il confine tra il Livello 3, dove vivono le operazioni di produzione, e il Livello 4, dove vive l'azienda. Un ordine di produzione va giù. Un programma di produzione va giù. Una performance di produzione sale, con le quantità, i tempi, i consumi, gli scarti e i risultati di qualità. Un lotto di materiale va giù come promessa e sale come fatto. Lo standard è asciutto e vale la pena leggerlo, perché risolve discussioni che altrimenti si ripresentano ogni sei mesi: un ordine non è un programma, un consumo non è uno scarto, e un ordine di lavoro non è un centro di lavoro.

Esiste una forma XML di quel vocabolario, chiamata B2MML, mantenuta da MESA International, che codifica gli oggetti ISA-95 come schemi in modo che due sistemi possano scambiarsi un ordine senza una riunione. La maggior parte delle integrazioni moderne non usa B2MML direttamente; usa un'API REST e JSON, e il vocabolario sopravvive nei nomi dei campi. Ciò che conta non è l'involucro. È che entrambe le parti concordino su cosa sia un ordine e quando smette di esserlo.

Verso il basso, il traffico è piccolo ed è per lo più intenzione: ordini, quantità, date, priorità, la distinta base, il ciclo, le specifiche del cliente, il costo standard. Verso l'alto, il traffico è grande ed è per lo più evidenza: cosa è stato consumato, cosa è stato prodotto, cosa è stato scartato, quando la macchina si è fermata, quale operatore era loggato, quali parametri sono stati registrati, quale controllo è passato o fallito, e quanto è costato tutto.

Il meccanismo che lo trasporta è un'API, e il modo in cui l'agente usa quell'API è la parte di questo capitolo che metterei davanti a un revisore.

L'agente non scrive nel database. Non ha una connessione SQL, nessuna credenziale per il server di database e nessuna capacità di inserire una riga. Si autentica come un utente nominato --- un utente creato per esso, con un nome che dice cosa è, e un insieme di diritti di accesso che una persona ha concesso deliberatamente --- e presenta un token a ogni chiamata. In un'implementazione dove Odoo è davanti a un API gateway, quel token è un JWT, un JSON Web Token, firmato dal gateway e di breve durata, così che un token rubato scada in pochi minuti. In un'implementazione dove l'agente parla direttamente a Odoo, il token è la chiave API che Odoo emette per quell'utente nelle sue versioni recenti, presentata come bearer token a ogni richiesta. In entrambi i casi l'effetto è lo stesso: ogni chiamata arriva a Odoo come una richiesta da un utente, e Odoo applica le regole che l'azienda ha scritto per quell'utente.

Questa ultima frase è l'intera argomentazione, e merita di essere spiegata. Quando l'agente registra un consumo di quaranta sedi del cuscinetto contro il lavoro 4471, Odoo fa ciò che fa per un essere umano che registra lo stesso consumo. Verifica che l'utente possa scrivere su quell'ordine. Verifica che la posizione abbia le scorte. Crea il movimento di scorte, aggiorna la valutazione e scrive la scrittura contabile se l'azienda è configurata per farlo. Applica le regole multi-azienda se il gruppo ha più di un'entità legale. E scrive una riga nella traccia di controllo con il nome dell'utente e l'ora.

Una scrittura diretta nel database non fa nulla di tutto ciò. Imposta un numero in una colonna, e il numero è ora vero nel database e falso ovunque altrove: le scorte sono sbagliate, la valutazione è sbagliata, la scrittura contabile non esiste e la traccia di controllo dice che qualcosa è cambiato, se dice qualcosa. Ho visto uno stabilimento dove un'integrazione ha scritto consumi direttamente per due anni, e l'inventario di fine anno era fuori di un importo che ha richiesto a tre persone sei settimane per trovare, e la causa era una regola di arrotondamento che Odoo applica e l'integrazione no.

![Diagram](../../assets/diagrams/d13-erp-boundary.IT.svg)

## Le Parti che Possono Essere Sostituite

La stretta di mano non è un unico programma. È un insieme di servizi con un contratto ciascuno: l'API gateway che autentica l'agente, lo storico che risponde su ciò che lo stabilimento ha misurato, il motore di documenti che trasforma un ordine in un PDF, il ponte vocale che trasforma una chiamata in una trascrizione, l'istanza Odoo che possiede la transazione. Ciascuno di essi può essere sostituito senza riscrivere gli altri, e questo è ciò che la composabilità significa in pratica. È anche per questo che la parola microservizio non è una moda in questo capitolo: un servizio è abbastanza piccolo da essere compreso, sostituito e testato da una persona, e il contratto tra due servizi è l'unica cosa che deve rimanere stabile.

L'interoperabilità è la stessa idea vista dall'esterno. Lo stabilimento non compra un monolite e si adatta ad esso; tiene Odoo per il denaro, lo storico per il processo, il motore di documenti per la legge, e chiede all'agente di comporli. La composizione è il prodotto. I servizi sono le parti.

## I tre proprietari

Le dispute sul confine sono sempre le stesse tre, e la tabella è il modo più breve per risolverle.

| Oggetto | L'ERP possiede | Il MES possiede | L'agente possiede |
|---|---|---|---|
| Ordine | La promessa commerciale: quantità, prezzo, data, cliente, condizioni | Il ciclo e le operazioni che la soddisferanno | La scelta di quale ordine esegue dopo quando due non possono entrambi |
| Consumo | Il movimento di scorte, la valutazione, il costo | Il materiale effettivamente prelevato, per lotto, alla macchina | La sostituzione quando il lotto specificato non c'è |
| Scarto | La conseguenza finanziaria e la nota di accredito | L'evento, il codice motivo, la quantità, l'evidenza | La decisione di fermare, rilavorare o accettare, entro l'involucro |
| Programma | La data promessa al cliente | La sequenza che può essere eseguita questa settimana | Il ridisegno quando la realtà non concorda |
| Qualità | La specifica e il rilascio | La misurazione e il record di deviazione | Il blocco, quando un parametro esce dalla banda |
| Costo | Lo standard, l'effettivo, lo scostamento | Le ore, i consumi, i fermi macchina | Il compromesso tra due costi, prezzato |
| Record | Conservazione e entità legale | La genealogia as-built | L'assemblaggio del documento e la richiesta di firma |

Leggi le tre colonne da sinistra a destra e la regola appare senza essere enunciata. L'ERP possiede la transazione. Il MES possiede l'evento. L'agente possiede la decisione tra di loro.

Una transazione è una cosa che ha una conseguenza finanziaria e un'identità legale: un ordine, una fattura, un movimento di scorte, un pagamento. Appartiene all'ERP perché l'ERP è dove il denaro viene contato e dove il revisore guarda, e perché una transazione che esiste in due sistemi è una transazione che alla fine verrà contata due volte.

Un evento è una cosa che è accaduta in un luogo e in un momento: una macchina è partita, un lotto è stato caricato, un controllo è fallito, un pallet è stato avvolto. Appartiene al MES perché il MES è dove si trova l'orologio dello stabilimento, e perché la risoluzione dell'evento è più fine della risoluzione della transazione. L'ERP non ha bisogno di sapere che il forno è andato alla deriva per nove minuti. Ha bisogno di sapere che l'ordine è stato completato venerdì e costato quanto è costato.

Una decisione è una cosa che ha una ragione: eseguire questo prima di quello, bloccare questo lotto, chiamare questo cliente, sostituire questo lotto. Appartiene all'agente, perché l'agente è l'unico dei tre che può vedere la transazione, l'evento e la ragione allo stesso tempo, e perché una decisione che non è registrata da nessuna parte è una decisione che verrà presa di nuovo, peggio, da qualcuno che non sa che è stata presa prima.

Le dispute si dissolvono quando chiedi quale dei tre sia un dato oggetto. Il programma è il caso classico. L'ERP possiede la data, perché la data è una promessa con un prezzo attaccato. Il MES possiede la sequenza, perché la sequenza dipende da un'attrezzatura, un utensile e una macchina che l'ERP non ha mai visto. L'agente possiede il ridisegno, perché il ridisegno è una decisione che scambia l'uno contro l'altro, e lo scambio deve essere fatto da qualcosa che può vedere entrambi i lati e spiegarsi in seguito. Uno stabilimento che lascia che l'ERP possieda la sequenza ottiene un piano commercialmente corretto e fisicamente impossibile. Uno stabilimento che lascia che il MES possieda la data ottiene una promessa che l'officina ha fatto a se stessa.

## L'obiezione dell'impiegato

L'obiezione è quella che ricevo da ogni architetto di integrazione, ed è consegnata con la particolare stanchezza di una persona che è stata chiamata a far parlare due sistemi per vent'anni.

*Se l'agente agisce come un utente tramite un'API, hai costruito il più costoso impiegato di inserimento dati della storia. Digita alla velocità di un endpoint REST. Non può fare nulla che una persona con un login non potrebbe fare. E quando l'API non ha l'endpoint di cui hai bisogno --- e non ce l'ha mai --- passerai tre mesi a scrivere un modulo per aggiungerne uno. Perché non scrivere direttamente nel database e finire?*

La prima metà è vera e non è un insulto. Un impiegato è esattamente ciò che l'agente è al confine, e un buon impiegato vale molto. Il valore non è nella digitazione. È nel fatto che la digitazione avviene nel momento dell'evento, con l'evidenza allegata, nell'ordine giusto, senza essere dimenticata un venerdì pomeriggio.

La seconda metà è dove l'obiezione diventa utile. L'API è più lenta di una scrittura nel database, ed è più ristretta, e talvolta manca della chiamata di cui hai bisogno. Questo è un costo reale, e la risposta non è aggirarla. La risposta è che l'endpoint mancante è una decisione che il fornitore non ha ancora preso, e il modo per ottenerlo è un modulo, un controller o una conversazione con il fornitore, tutti i quali lasciano intatte le regole. Un bypass lascia le regole indietro, e le regole sono l'azienda.

C'è una terza cosa da dire, ed è sulla responsabilità. Quando l'agente scrive tramite l'API, la traccia di controllo dice che un utente nominato ha fatto una cosa nominata a un'ora nominata. Quando un'integrazione scrive nel database, la traccia di controllo dice che un processo è stato eseguito, e il processo non ha un nome che un tribunale accetterà. Una fabbrica che non può dire chi ha cambiato la cifra delle scorte non ha automatizzato nulla. Ha rimosso una persona da un registro.

Il limite onesto è questo: un agente con un account utente è un utente, e a un utente possono essere concessi troppi diritti. La disciplina è creare l'account con i diritti minimi necessari agli strumenti, rivedere quei diritti quando gli strumenti cambiano, e trattare la password dell'account come un segreto con una data di rotazione, che è la stessa disciplina che un'azienda applica a un amministratore umano e applica meno affidabilmente a un robot. L'involucro di un capitolo precedente ha una riga per questo: ciò che l'agente può fare senza chiedere. I diritti di accesso sono la forma tecnica di quella riga, e dovrebbero essere scritti dalla stessa persona che ha scritto l'involucro.

## Il confine come contratto

Un'integrazione, alla fine, è un contratto, e un contratto ha tre parti.

Ha un vocabolario: le parole che entrambe le parti usano per gli oggetti che attraversano, definite una volta, con un'unità e una direzione. Ordine, operazione, consumo, scarto, costo, lotto, rilascio. Un contratto il cui vocabolario è ambiguo è un contratto che sarà oggetto di contenzioso, e il contenzioso si chiama riunione di riconciliazione.

Ha un orologio: il momento in cui ciascuna parte è autorevole. L'ERP è autorevole per la data finché il MES non segnala un completamento; dopo di ciò, il MES è autorevole per ciò che è stato prodotto, e l'ERP è autorevole per ciò che è costato. Un contratto senza un orologio produce due sistemi che sono entrambi giusti e non concordano.

E ha una traccia di controllo: un registro di ciò che è attraversato, quando, in quale direzione e su autorità di chi. Non un file di log che si sovrascrive dopo sette giorni. Un registro con la conservazione richiesta dalla normativa, collegato all'ordine a cui appartiene, in modo che la domanda *perché questa fattura dice 23.760* possa essere risposta seguendo la traccia fino al documento di trasporto e al registro di lotto e ai nove minuti in cui la linea è stata rallentata.

Paolo accetta il piano alle 7:31. Le sedi del cuscinetto vengono messe a posto alle 8:05, che è quando arriva il carrellista, e l'agente nota il movimento di scorte e conferma che il lavoro 4471 può iniziare mercoledì. Il cliente di Parma riceve una conferma alle 8:12, via email, con la nuova data. Il servizio al mandrino di giovedì rimane dov'era, e la macchina a tre assi riceve un lavoro che non si aspettava, e l'attrezzaggio viene caricato martedì pomeriggio perché l'agente lo ha spostato lì.

Niente di tutto ciò è drammatico. È un lunedì mattina in un'officina meccanica con nove ordini e cinque macchine, e la differenza tra questo lunedì e i lunedì precedenti è che le cinque storie sono state riconciliate in ventuno minuti da una persona con una tazza di caffè, invece di due ore da una persona con una lavagna bianca, e che la ragione del rifiuto sul 4473 è scritta e sarà lì la prossima volta.

L'anatomia è completa. Il cloud contiene i dati, lo strumento dà all'agente le mani, i dati hanno una forma, il ciclo gira alla velocità dello stabilimento, la voce raggiunge le persone, la carta si fa da sé, e l'ERP e lo stabilimento si stringono la mano su un confine che entrambi possono difendere.

Ciò che resta è vedere l'intero corpo in movimento, in dieci fabbriche, in dieci forme di produzione, in dieci mattine in cui l'imprevisto è arrivato. La prima è una vetreria in provincia di Bergamo, alle 03:12, con un forno che ha iniziato a andare alla deriva.
