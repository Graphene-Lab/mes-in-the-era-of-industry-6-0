# Capitolo 7 --- La nuvola dentro i muri

Paolo Valli mi accompagna giù per una scala di servizio dietro il crib degli attrezzi alle Officine Valli, a Brescia, alle 11:20 di un martedì di febbraio, e apre una porta d'acciaio con una chiave che tiene appesa a un gancio nel suo ufficio. La scala è stretta e la vernice sul corrimano si è consumata fino al metallo al centro, dove quarant'anni di mani l'hanno tenuta. In fondo c'è un pianerottolo, un estintore e un odore che riconosco immediatamente: cemento freddo, polvere e il sottile odore di ozono di una stanza delle batterie.

La stanza è di circa nove metri quadrati. Quattro armadi rack sono posizionati contro la parete di fondo, e i ventilatori al loro interno emettono un suono come una doccia lontana. Accanto agli armadi c'è un gruppo di continuità grande come un armadio, con un piccolo schermo verde che riporta il carico in un carattere che nessuno ha aggiornato dagli anni novanta. Sopra la porta, un cilindro rosso lungo quanto il mio braccio è fissato al muro, e il suo manometro è nel verde. La temperatura è di ventuno gradi, ed è l'unica stanza dell'edificio dove la temperatura non cambia mai.

Sulla porta, all'altezza degli occhi, c'è una scheda laminata. Ha due nomi e due numeri di telefono, stampati in un carattere grande e calmo, il tipo che una persona sceglie quando si aspetta che il lettore abbia fretta. Ho visto questa scheda prima, sulla porta di un ripostiglio alla fine di un corridoio in una vetreria in provincia di Bergamo, e sono arrivato a considerarla il documento più onesto della manifattura italiana. Dice, in otto parole, che la memoria dell'azienda dipende da due persone che potrebbero essere in vacanza.

Paolo sta sulla soglia con le mani in tasca e mi lascia guardare. Il primo armadio rack contiene l'ERP, il secondo contiene il file server dove risiedono i disegni, il terzo contiene una scatola collegata in rete con otto anni di dati delle macchine, e il quarto contiene i backup, che sono anche copiati su un disco che lui porta a casa il venerdì. Sopra il terzo armadio c'è una piccola scatola grigia con una luce verde, e quando gli chiedo cosa fa, dice: "L'assistenza remota. Il contratto di manutenzione." Lo dice con il tono di un uomo che descrive il contatore del gas.

"Quanto spesso scendi qui?" chiedo.

Lui ci pensa. "Due volte l'anno. Quando il commercialista ha bisogno del backup, e quando qualcosa si rompe."

La stanza è i metri quadrati più preziosi dell'azienda. Le macchine di sopra valgono di più, nel modo in cui una casa vale più dell'atto di proprietà, ma l'atto è ciò che rende la casa tua. Tutto ciò che Officine Valli sa --- quale utensile ha tagliato quale commessa, quale cliente paga in ritardo, quale revisione di quale disegno è andata a quale macchina, com'è stato l'ultimo quinquennio di ore mandrino --- è in questi quattro armadi, dietro una porta chiusa a chiave con una chiave che appende a un gancio in un ufficio dove vanno anche le pulizie.

Questo è il primo fatto di questo capitolo, e non è un fatto sulla tecnologia. La conoscenza di una fabbrica vive in una stanza che nessuno visita, e la ragione per cui nessuno visita è che la stanza funziona. Una stanza che funziona è una stanza che scompare.

## La stanza che nessuno visita

C'è un'economia di questa negligenza, e vale la pena dirla chiaramente, perché spiega perché i prossimi vent'anni del software manifatturiero si combatteranno per un seminterrato.

Un'azienda come Officine Valli spenderà due milioni di euro per un centro di lavorazione senza una riunione, perché un centro di lavorazione produce trucioli e i trucioli sono ricavi. Spenderà trentamila euro per la stanza nel seminterrato dopo tre riunioni, perché la stanza non produce nulla. La stanza è un centro di costo nei conti e una condizione di esistenza nella realtà, e i conti non hanno mai avuto una voce per le condizioni di esistenza. Così la stanza riceve gli armadi rack più economici, il secondo miglior switch e un UPS dimensionato per un carico più piccolo nel 2014 e che emette un bip una volta al mese da allora.

La negligenza è razionale, ed è anche la ragione per cui la stanza sta per diventare lo spazio più conteso dello stabilimento. Dieci anni fa la stanza era chiusa. Aveva una porta, la chiave era sul gancio, e l'unico modo in cui i dati uscivano era su un disco che Paolo portava al commercialista. Poi, una fibra alla volta, la stanza ha acquisito una seconda porta. La scatola di assistenza remota. Il backup su un servizio cloud che il precedente consulente IT ha impostato e non ha documentato. La dashboard che un fornitore ha installato, che legge dallo storico e scrive su un server a Francoforte. L'account email che inoltra i report di produzione ai telefoni di tre persone.

Ciascuna di quelle porte è stata aperta per una buona ragione, da una persona che stava risolvendo un problema quel pomeriggio. Nessuno ha disegnato l'edificio con tutte le porte sopra. Non c'è disegno. Questa è la condizione della fabbrica privata nel 2026: una stanza piena di tutto ciò che sa, con un numero di uscite che nessuno ha contato, e una scheda laminata che ti dice a chi chiamare quando una di esse si rivela un errore.

La domanda che questo capitolo pone non è se la fabbrica dovrebbe avere una cloud. È dove dovrebbe essere la cloud, e chi tiene la chiave.

## Cosa vale la ricetta

Nel giugno 2013 ero in un hotel a Bologna, per un lavoro che non aveva nulla a che fare con tutto questo, e leggevo i giornali come li leggi in un hotel: tardi, al bar, con l'audio spento su un televisore montato troppo in alto. La storia di quella settimana erano le rivelazioni di un ex appaltatore della National Security Agency americana, e i programmi avevano nomi che sembravano mobili: PRISM, attivo dal 2007, e la Sezione 702 del Foreign Intelligence Surveillance Act, legge dal 2008. The Guardian e The Washington Post pubblicarono i documenti. L'anno seguente i due giornali condivisero un Premio Pulitzer per il lavoro.

Ricordo l'argomento che seguì, e ricordo di aver pensato che si stesse svolgendo nella valuta sbagliata. L'argomento riguardava le email, i metadati, chi telefonava a chi. L'email è la cosa meno preziosa che una fabbrica possiede. Una fuga di email è imbarazzante per una settimana. Contiene una trattativa, un reclamo, uno scherzo su un cliente, e niente di tutto ciò è l'azienda.

L'azienda è nell'altra stanza. È la ricetta: la curva di temperatura per il forno di ricottura, il rapporto di rottame che mantiene stabile la fornace, la pressione alla quale si forma la filettatura di un tappo senza sbavatura, la sequenza di aggiunte in un reattore che nessuno fuori dallo stabilimento ha mai scritto in quell'ordine. È l'elenco clienti con i prezzi e il comportamento di pagamento allegati. È il registro di lotto, che in uno stabilimento farmaceutico è un documento legale e in uno alimentare è la differenza tra un richiamo e un pomeriggio negativo. È la curva di resa su una linea di moduli di potenza a Catania, che rappresenta undici anni di esperimenti e vale di più, per megabyte, di qualsiasi altra cosa l'azienda possieda.

Una ricetta è diversa da un segreto in un modo importante. Un segreto può essere tenuto in una testa. Una ricetta deve essere scritta per essere usata, e deve essere scritta in un luogo dove quattrocento persone possano raggiungerla, e il luogo dove quattrocento persone possono raggiungerla è un database, e il database è in una stanza con una porta.

Ecco perché la questione della cloud non è una questione sui computer. È la questione di chi può leggere la ricetta, e la risposta deve essere disponibile senza un avvocato. Questo è ciò che significa sovranità in una fabbrica, e non ha nulla a che fare con le bandiere. Significa che quando un cliente chiede dove sono i dati, e un regolatore chiede chi ha accesso, e un revisore chiede cosa è successo al registro tra marzo e giugno, qualcuno nell'edificio può rispondere in una frase. Se la risposta richiede una chiamata all'ufficio legale di un fornitore, l'azienda ha già perso qualcosa che non può ricomprare.

## Tre attacchi e ciò che hanno insegnato

La seconda ragione per cui la stanza è importante è che le porte aperte per comodità sono anche le porte che si aprono dall'esterno.

Una volta ho partecipato a un esercizio da tavolo in uno stabilimento del Veneto, in una sala riunioni con un proiettore e un piatto di biscotti, dove un consulente ha chiesto alla stanza una domanda semplice: internet è sparito per una settimana, cosa si ferma? Il direttore dello stabilimento ha detto che la linea continua. Il responsabile della manutenzione ha detto che la linea continua per quattro giorni se i ricambi sono nell'armadio. Il responsabile della logistica non ha detto nulla per un po', e poi ha detto che mercoledì nessuno saprebbe cosa spedire, perché le istruzioni di spedizione arrivavano dall'ERP, e l'ERP era a Francoforte.

Quella risposta è l'intera lezione. Lo stabilimento può produrre cose senza internet. Non può decidere cosa produrre, per chi, a quale prezzo e con quale documentazione. La parte della fabbrica che vive nella cloud non sono le macchine. È l'intenzione.

La storia degli ultimi quindici anni è una storia di quell'intenzione attaccata.

Nel 2010 il mondo ha conosciuto Stuxnet, un software che era penetrato in un impianto di arricchimento dell'uranio e aveva ordinato a un gruppo di centrifughe di girare a una velocità che le avrebbe distrutte, mentre riferiva alla sala di controllo che tutto era normale. Fu il primo caso ampiamente studiato di un'arma che attaccava un sistema di controllo piuttosto che un computer, e risolse una disputa che l'industria dell'automazione aveva con sé stessa dagli anni novanta. Un sistema di controllo è un bersaglio. L'air gap è una storia che ci siamo raccontati.

Nel giugno 2017, NotPetya si diffuse attraverso la rete di una compagnia di spedizioni in poche ore. Maersk perse gran parte della sua tecnologia informatica --- server, terminali, i sistemi che prenotano container e stampano polizze di carico --- e dovette ricostruirli da backup e da carta. La stima dell'azienda del costo arrivò a diverse centinaia di milioni di dollari. Ciò che è istruttivo di NotPetya non è il malware. È che il recupero dell'azienda dipendeva da un singolo controller di dominio in un ufficio distante che per caso era offline, e dal fatto che qualcuno avesse testato un backup. Il piano di emergenza era una stanza, un elenco di nomi e una decisione presa da persone che avevano provato.

Nel maggio 2021 una compagnia di gasdotti negli Stati Uniti chiuse oltre ottomila chilometri di tubazioni dopo un attacco ransomware alla sua rete aziendale. Il gasdotto stesso non fu danneggiato. Il sistema di fatturazione lo fu. Fu pagato un riscatto, parte fu poi recuperato, e per diversi giorni gli automobilisti del Sud-est fecero la coda ai distributori perché un paese aveva costruito una catena di approvvigionamento fisica sopra un sistema di fatturazione.

Tre attacchi, tre lezioni, e la terza è quella che conta per una fabbrica. La superficie di attacco non è la macchina. È la connessione tra la macchina e l'intenzione, e quella connessione è stata aggiunta una comodità alla volta, da persone che stavano risolvendo un problema quel pomeriggio.

## La forma della cloud

Quindi la cloud industriale privata inizia, in pratica, con un disegno che nessuno ha mai fatto: la mappa di ogni porta che esce dal seminterrato.

L'architettura che ne deriva non è esotica. Alla base, un edge gateway si trova nello stabilimento, sul lato OT di un firewall, e parla i linguaggi delle macchine: Modbus, OPC UA, qualunque cosa i PLC offrano. Il gateway fa il buffering. Tiene settantadue ore di dati su un disco locale, e tiene l'ultima versione valida di ogni ricetta e ogni istruzione di lavoro, così che se il collegamento alla cloud fallisce alle due del mattino, la linea può ancora essere informata di cosa produrre. Il gateway è la parte della cloud che vive dentro i muri, ed è la parte che non deve mai dipendere dalla parte che non lo fa.

Sopra il gateway, la cloud privata: un piccolo cluster, tre nodi e un database, in esecuzione nel seminterrato o in una colocation a pochi chilometri di distanza, con una seconda copia in un altro edificio. Container, orchestrati da Kubernetes, così che un servizio possa essere spostato da un nodo all'altro senza che nessuno se ne accorga, e così che un aggiornamento sia una sostituzione rolling piuttosto che un sabato sera. Il cluster non è una moda. È un modo di creare un sistema che può essere riparato da una persona alle tre del mattino, che è l'unico test di infrastruttura che abbia mai contato.

Tra le parti, mutual TLS. Ogni servizio presenta un certificato, e ogni servizio controlla il certificato di quello con cui parla, in entrambe le direzioni. Questo è un piccolo fatto tecnico con una grande conseguenza organizzativa: non c'è chiamante anonimo all'interno del sistema. Un servizio che non può dimostrare cosa è non riceve risposta, il che significa che un container compromesso non può chiedere silenziosamente allo storico otto anni di dati della fornace.

Intorno a tutto, segmentazione, nel senso della IEC 62443, la serie di standard per la sicurezza dei sistemi di automazione e controllo industriale. La parte che si applica a un prodotto come questo è la 62443-4-1, che riguarda come il software è costruito --- threat modeling, sviluppo sicuro, un processo per il patching --- e la parte che si applica allo stabilimento è la 62443-3-3, che riguarda zone e condotti e livelli di sicurezza. Il vocabolario è burocratico e l'idea è semplice: la rete di controllo è una zona, la rete aziendale è un'altra zona, e le uniche cose che attraversano tra loro sono le cose che qualcuno ha scritto e approvato.

![Diagram](../../assets/diagrams/d07-private-cloud.IT.svg)

La ragione per cui tutto questo vale la pena è una proprietà che l'industria chiama data gravity, una frase in circolazione dal 2010 circa. I dati sono pesanti. Si accumulano dove vengono prodotti, e diventano più pesanti man mano che si accumulano, perché ogni nuova analisi vuole la storia che è già lì. Un modello è leggero. Il modello che legge una curva della fornace è di pochi gigabyte; la curva stessa, da millequattrocento sensori campionati una volta al secondo, è centoventi milioni di numeri al giorno, e otto anni di essa è una stanza.

Quindi ci sono due modi per metterli insieme. Puoi inviare i dati al modello, il che significa una linea dedicata, un accordo legale, una copia che non controlli più, e una bolletta mensile che cresce con la storia che conservi. Oppure puoi inviare il modello ai dati, il che significa un download e un aggiornamento. Il primo è ciò che ha fatto l'ultimo decennio del software industriale, perché era più facile vendere un abbonamento che installare un cluster. Il secondo è ciò che fa una fabbrica quando ha capito che la sua storia è l'asset.

Il confine IT/OT, in questa architettura, non è una preferenza IT. È un confine di sicurezza. Da un lato, un sistema che può fermare una macchina. Dall'altro, un sistema che può inviare un'email. I due devono essere in grado di scambiare un insieme specifico e enumerato di messaggi, e nient'altro, perché il modo di guasto di una rete di controllo si misura in feriti e il modo di guasto di una rete aziendale si misura in fatture. Ogni diagramma di architettura che ho visto che ha ignorato questa distinzione alla fine l'ha acquisita, di solito dopo un incidente.

## L'obiezione sulla competenza

L'obiezione è la più forte del capitolo, e viene dal miglior direttore IT che conosco, davanti a un caffè, con quella particolare piattezza di un uomo che ha ripulito dopo i progetti degli altri.

"Il nostro seminterrato non è una cloud. Una cloud pubblica ha più ingegneri della sicurezza di quanti impiegati abbiamo noi. Se metti i dati della fabbrica in una stanza con una chiave appesa a un gancio, non l'hai resa sovrana. L'hai resa un bersaglio con una serratura che una addetta alle pulizie può aprire."

Ha ragione sulla stanza. Un seminterrato mal gestito è peggio di una cloud pubblica ben gestita, e la maggior parte dei seminterrati sono mal gestiti, perché la persona che li gestisce sta anche gestendo l'ERP, i telefoni e la stampante al secondo piano. Il modo di guasto della cloud privata non è l'attacco. È la negligenza: il backup che non è mai stato ripristinato, il certificato scaduto a marzo, lo switch con la spia arancione che tutti hanno deciso di ignorare.

Tre cose rispondono all'obiezione, e nessuna è uno slogan.

La prima è che la domanda non è dove sono i fili. È chi tiene le chiavi e chi può essere costretto a consegnarle. Un provider di cloud pubblico è un'azienda in una giurisdizione, soggetta alla legge di quella giurisdizione, e la ricetta di una fabbrica è un documento commerciale che un tribunale può ordinare di produrre. Non è una critica al provider. È una descrizione dell'accordo, e un direttore di stabilimento che non lo ha letto non ha preso una decisione; ha accettato un default.

La seconda è che la cloud privata, fatta bene, non è qualcosa che una fabbrica costruisce da sola. È un piccolo numero di pattern consolidati, installati e mantenuti da qualcuno che lo fa ogni settimana, con il nome della fabbrica sul contratto e le persone della fabbrica nel runbook. Il pattern non è "lo faremo da soli". Il pattern è "lo possediamo e qualcuno di competente lo gestisce", che è esattamente come la fabbrica tratta le sue fornaci, i suoi compressori e il suo sistema antincendio.

La terza è quella onesta, ed è quella che il mio amico stava davvero chiedendo. Una cloud privata è sovrana solo se è testata. La scheda sulla porta non basta. Una volta al trimestre, qualcuno ripristina un backup in un cluster vuoto e controlla che la storia della fornace ci sia. Una volta al mese, qualcuno legge l'elenco dei certificati e vede quale scade per prossimo. Una volta all'anno, qualcuno cerca di raggiungere lo storico da un portatile nel parcheggio e fallisce. Senza questi tre rituali, la stanza nel seminterrato è una convinzione, e una convinzione non è un'architettura.

Ciò che ne consegue non è che ogni byte debba restare a casa. Alcuni dati possono uscire, e alcuni dovrebbero: un bundle diagnostico, un benchmark anonimizzato, un aggiornamento del modello. Il confine è tracciato per dato, non per ideologia, e il disegno è un documento commerciale con una data. Quel documento è il prodotto effettivo della cloud privata. Gli armadi rack sono solo dove viene tenuto.

## Il Hub

C'è un'ultima ragione per cui la cloud appartiene dentro i muri, ed è la ragione per cui questo capitolo si trova all'inizio della Parte II piuttosto che in una sezione sull'infrastruttura.

L'agente ha bisogno di quattro cose nella stessa stanza. Ha bisogno di sapere cosa ha fatto la macchina, che è la telemetria. Ha bisogno di sapere cosa ha chiesto il cliente, che è l'ordine. Ha bisogno di sapere cosa la legge e il cliente richiedono di essere scritto, che è la specifica e il registro. E ha bisogno di sapere cosa ha deciso l'ultima volta, e perché, e cosa è successo, che è la memoria.

In uno stabilimento che ha comprato quattro sistemi da quattro fornitori, quelle quattro cose vivono in quattro posti, e l'integrazione tra di esse è un progetto che richiede diciotto mesi e produce un rapporto di cui nessuno si fida. In una cloud privata, vivono in un unico database, con un unico orologio, e il join tra di esse è una query. Non è una piccola comodità. È la differenza tra un sistema che può correlare un deriva della fornace con un rapporto di rottame e un sistema che può solo stampare entrambi i numeri sulla stessa pagina.

La memoria dell'agente, in questa architettura, è una tabella. Ha un timestamp, un soggetto, un'osservazione, un'azione, una ragione e un esito, e si trova nello stesso cluster degli ordini e della telemetria, così che la domanda "è già successo, e cosa abbiamo fatto" riceve risposta in millisecondi piuttosto che in una riunione. Quella tabella è la cosa più preziosa nella stanza, più preziosa degli armadi rack, ed è la ragione per cui la stanza ha bisogno di una serratura che una addetta alle pulizie non possa aprire.

Paolo chiude la porta dietro di noi e riappende la chiave al gancio. Sulle scale mi dice che il cilindro è stato ricertificato l'anno scorso, e che l'UPS emette un bip perché la batteria è all'ottanta per cento, e che la sostituirà in primavera. Poi dice qualcosa che scrivo: "È strano. La stanza più importante dell'azienda, e ci penso due volte l'anno."

La stanza è dove la fabbrica tiene ciò che sa. Ma la conoscenza in una stanza chiusa è solo un registro. Per trasformarla in azione, l'agente ha bisogno di un modo per raggiungere lo stabilimento e spostare qualcosa, e questo richiede un tipo diverso di oggetto: non un database, e non un modello, ma uno strumento.

Questo è il prossimo capitolo.
