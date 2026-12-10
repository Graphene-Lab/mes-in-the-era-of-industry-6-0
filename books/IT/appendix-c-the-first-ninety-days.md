# Appendice C --- I primi novanta giorni

Uno stabilimento che decide di passare da un MES che registra a un agente che decide non inizia con un ordine di acquisto. Inizia con uno studio, e lo studio è economico, ed è l'unica parte del progetto che non può essere recuperata se fatta male. Questa appendice è la versione più breve e onesta del metodo. È scritta per la persona che dovrà eseguirlo.

## Le dieci regole

1. **Studia l'azienda prima di scegliere lo strumento.** Uno stabilimento che produce duemila bicchieri all'ora e uno stabilimento che produce una macchina ogni tre mesi non hanno bisogno delle stesse decisioni, e quindi non hanno bisogno dello stesso software.
2. **Inventaria le decisioni, non i dati.** Per ogni decisione: chi la prende, con quale frequenza, con quali informazioni, quanto tempo richiede e quanto costa quando è in ritardo. L'elenco è solitamente compreso tra quaranta e ottanta voci. È la specifica reale.
3. **Scegli tre decisioni per la prima busta.** Dovrebbero essere frequenti, misurabili, reversibili e costose quando sono in ritardo. Un cambio produzione, una rianalisi della sequenza, un blocco qualità. Non una spesa in conto capitale, non un interblocco di sicurezza, non un contratto con il cliente.
4. **Scrivi la busta su una pagina.** Denaro, tempo, sicurezza, promessa al cliente. Cosa l'agente può fare, cosa richiede una seconda chiave, cosa è vietato. Se non sta in una pagina, non è una busta; è un manuale di policy.
5. **Costruisci il più piccolo strumento che possa agire.** Un plugin, i formati propri dell'azienda, le tre decisioni. Resisti al documento di requisiti di quattrocento pagine; congela l'azienda nel momento dello studio.
6. **Esegui in modalità ombra per almeno due settimane.** L'agente decide, un umano agisce, e le due decisioni vengono confrontate. Il primo disaccordo è il documento più prezioso che il progetto produrrà.
7. **Misura la decisione, non il software.** Tempo dall'evento alla decisione, tempo dalla decisione all'azione, costo dell'azione, costo del controfattuale. Se i numeri non si muovono, il progetto non è iniziato.
8. **Dai la busta al capo turno, non all'agente.** L'autorità informale del capo turno è dove risiede la conoscenza reale dello stabilimento. Se l'agente la minaccia, lo stabilimento sconfiggerà l'agente in silenzio.
9. **Tieni un umano nel loop per le eccezioni.** L'agente escalata ciò che non può decidere. La lista di escalation è un documento vivente; revisionala ogni mese.
10. **Revisiona al giorno novanta, e sii disposto a rimuovere una decisione dalla busta.** L'autonomia si guadagna e può essere ritirata. Uno stabilimento che non può ritirarla non ha progettato governance; ha progettato una dipendenza.

## Lo studio, in una settimana

**Giorno uno.** Cammina nello stabilimento con il responsabile della produzione. Fai una domanda a ogni stazione: cosa decidi qui, e cosa ti serve per deciderlo? Scrivi le risposte con le parole dello stabilimento, non con parole da software.

**Giorno due.** Siediti con il pianificatore per un intero ciclo di pianificazione. Osserva cosa propone il sistema e cosa cambia il pianificatore. Ogni cambiamento è una decisione che il sistema non poteva prendere, e ogni cambiamento è un candidato per lo strumento.

**Giorno tre.** Siediti con il responsabile qualità e il pianificatore della manutenzione. Chiedi le ultime dieci non conformità e gli ultimi dieci fermi non pianificati. Per ciascuno, ricostruisci la timeline: quando è apparso il primo segnale, quando qualcuno se n'è accorto, quando è stata presa la decisione, quanto è costato.

**Giorno quattro.** Leggi i dati. Non le dashboard: i tag, i protocolli, lo storico, i tassi di campionamento. Conta quanti tag hanno un proprietario, un'unità e un significato. Il numero è solitamente inferiore a quanto lo stabilimento si aspetta, e determina le dimensioni dell'integrazione.

**Giorno cinque.** Scrivi l'inventario delle decisioni e la prima busta. Presenta entrambi al direttore dello stabilimento e al proprietario in un'ora. Se non sono d'accordo con l'inventario, l'inventario è sbagliato, perché loro conoscono lo stabilimento e tu no.

## I tre prompt che avviano uno stabilimento

Il primo prompt è una domanda: *Cosa è in ritardo, e perché?* Insegna all'agente a leggere il portafoglio ordini, il programma e lo stabilimento, e produce una risposta che un umano può verificare contro ciò che già sa.

Il secondo prompt è una proposta: *Cosa faresti?* Chiede una decisione, con alternative e costi, senza l'autorità di agire. Questa è la modalità ombra nella sua forma più pura, ed è dove la busta viene testata.

Il terzo prompt è un'istruzione: *Fallo, e dimmi.* È il primo trasferimento di autorità, e dovrebbe essere concesso per una decisione, per una settimana, con una revisione alla fine. Se la revisione è positiva, la busta cresce. Se non lo è, la decisione torna a un umano e il motivo viene scritto.

## Il punteggio del pilota

Sei numeri, misurati prima del pilota e alla fine, nelle stesse unità e dalla stessa fonte. Se un numero non può essere misurato prima del pilota, non può essere rivendicato dopo.

| Misura | Cosa conta | Target tipico |
| :--- | :--- | :--- |
| Latenza decisionale | Minuti dal primo segnale alla decisione, per le tre decisioni nella busta. | Dimezzato |
| Rilavorazione e scarti | Unità o chilogrammi per mille, con i codici motivo invariati. | Giù del 10 al 20 percento |
| Rispetto del programma | Ordini finiti nella data promessa, senza override manuale. | Su di 5 a 10 punti |
| Straordinari | Ore pagate fuori dal piano, per causa. | Piatto o in calo |
| Escalation | Decisioni inviate a un umano, per motivo, a settimana. | Stabile o in calo, mai zero |
| Override | Decisioni che un umano ha invertito, con il motivo. | In calo, e ciascuna revisionata |

Gli ultimi due sono quelli che dicono la verità. Un pilota senza escalation ha una busta troppo stretta o un log incompleto. Un pilota senza override ha o un agente molto buono o uno stabilimento che ha smesso di controllare.

## La riunione di revisione

Novanta minuti, cinque persone, una pagina. La pagina ha i sei numeri, le tre decisioni, gli override e le escalation. La riunione risponde a quattro domande, in quest'ordine.

1. Quale decisione l'agente ha preso meglio di come l'avremmo presa noi, e qual è l'evidenza?
2. Quale decisione ha preso peggio, e cosa abbiamo imparato sulla busta?
3. Quale decisione dovrebbe entrare nella busta successivamente, e quale dovrebbe uscire?
4. Cosa ha smesso di fare lo stabilimento, e chi se n'è accorto?

La quarta domanda è quella che prevede se il cambiamento sopravviverà. Uno stabilimento che ha smesso di fare qualcosa --- smesso di stampare il rapporto di turno, smesso di chiamare il tecnico alle tre del mattino, smesso di riconciliare due fogli di calcolo --- ha cambiato un'abitudine, e un'abitudine cambiata è l'unica prova che un sistema è stato adottato. Uno stabilimento che ha aggiunto un sistema e non ha cambiato nulla ha comprato una dashboard con un abbonamento.

## Le domande da fare a un direttore di stabilimento

- Quali tre decisioni, se fossero state prese quattro ore prima, avrebbero fatto risparmiare più soldi l'anno scorso?
- Cosa sai alle 6:40 del mattino che il sistema non sa?
- Quali report stampi, firmi e archivi, e chi li legge?
- Quando la linea si ferma, chi decide cosa fare, e come lo sa?
- Quale promessa al cliente romperesti prima di rompere una regola di sicurezza?
- Cosa non permetteresti mai a un sistema di decidere, anche se avesse ragione ogni volta?
- Chi in questo stabilimento perderà autorità se questo funziona, e cosa guadagnerà?

L'ultima domanda è quella che decide il progetto. La tecnologia è la parte facile. Il trasferimento di autorità è il lavoro, e si fa una decisione alla volta, alla luce del sole, con un log e una ragione.
