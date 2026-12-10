# Kapitel 25 --- Der Graph, der weiß, warum

„Warum ist der Ausschuss im März gestiegen?“

Die Frage wird um Viertel nach neun an einem Dienstag im April gestellt, in der Glaskabine neben der Formlinie, von Ilaria Bianchi, die seit vier Jahren die Qualität bei Vetreria Bosco leitet und sie mit der flachen Stimme einer Person fragt, die sie bereits zweimal gestellt und zwei verschiedene Antworten erhalten hat.

Die erste Antwort kam aus der Schichtbesprechung, und es war der Scherben. Es ist immer der Scherben. Seit der Prozessor im Tal mehr Behälterglas und weniger Flachglas schickt, hat die Anlage gelernt, die Chargenstation zu verdächtigen, wie ein Mann mit einem schlechten Knie das Wetter verdächtigt. Die zweite Antwort kam aus der Instandhaltung, und es waren die Formen, die alt sind, und von denen alle übereinstimmen, dass sie ersetzt werden sollten, und die dieses Jahr nicht ersetzt werden, weil ein Satz 34.000 € kostet.

Bianchi glaubt keiner von ihnen, und sie hat einen Grund: Der Ausschuss ist nicht in der Chargenstation gestiegen. Er ist auf einem Abschnitt gestiegen.

Sie tippt die Frage, so wie sie sie einem Kollegen sagen würde, und die Antwort braucht vierzig Sekunden, und die meisten dieser Sekunden werden damit verbracht, ihre Arbeit zu zeigen.

Der Gang geht so. Ausschuss auf Abschnitt drei, im März, nach Fehlercode. Die größte Zunahme liegt nicht bei Steinen oder Schnüren, die sind Schmelzfehler, sondern bei Rissen und Brüchen, die am Kalten Ende gefunden wurden, ein Anstieg um 1,3 Punkte. Diese Fehler werden dem Artikel zugeschrieben, und der Artikel ist ein dünnwandiger Trinkbecher mit einer 2,8-Millimeter-Wand, den die Anlage seit Januar herstellt. Die Route des Artikels führt ihn durch Abschnitt drei und keinen anderen Abschnitt, weil Abschnitt drei der einzige ist, der für die dünne Wand eingerichtet ist. Der Fehler beginnt am siebten März und ist davor flach. Am sechsten März gibt es einen Instandhaltungsauftrag auf Abschnitt drei: Der Kühlkreislauf der Form wurde gereinigt. Der Auftrag wurde in vierzig Minuten mit dem Notiz *abgeschlossen, keine Abweichung* geschlossen. Der Kreislauf hat ein Manometer und keinen Durchflussmesser, sodass die einzige Aufzeichnung des Durchflusses die Position eines Ventils ist, das ein Techniker nach der Reinigung nach Gefühl eingestellt hat, und die Position, die er einstellte, war vier Prozent niedriger als die Position, die sie seit der Inbetriebnahme des Abschnitts hatte.

Drei Kandidaten kommen mit der Antwort zurück. Das Instandhaltungsereignis, mit einer Konfidenz von 0,58. Die Scherbencharge, mit 0,21, weil das Verhältnis den ganzen Monat über bei 39 gehalten wurde und der Graph sehen kann, dass die Chargenaufzeichnungen flach sind. Ein neuer Bediener am Kalten Ende in der zweiten Woche, mit 0,06, den der Graph als Korrelation markiert und ausdrücklich ablehnt, eine Ursache zu nennen, weil die Fehler nicht seinen Schichten folgen. Und ein Rest von 0,15 für die Ursachen, die der Graph nicht sehen kann.

Bianchi liest es zweimal und tut dann das, was zählt, was nicht ist, es zu akzeptieren. Sie geht zu Abschnitt drei mit einem Durchflussmesser, den sie aus der Instandhaltungswerkstatt ausgeliehen hat, und misst den Kreislauf, und der Durchfluss ist vier Prozent zu niedrig, und sie steht einen Moment da mit dem Instrument in der Hand und fühlt die besondere Befriedigung einer Person, deren Verdacht durch eine Zahl bestätigt wurde.

Der Ausschuss im April beträgt 1,9 Prozent. Niemand in der Anlage erinnert sich an die Besprechung.

## Die Form einer Relation

Ein Graph ist kein Diagramm. Das Wort wird für beides verwendet, und die Verwirrung kostet die Anlagen eine Menge Geld, also lohnt es sich, präzise zu sein.

Ein Diagramm ist ein Bild einer Zahl. Ein Graph, im Sinne, den dieses Kapitel verwendet, ist eine Menge von Dingen und eine Menge von Verbindungen zwischen ihnen: Knoten und Kanten. Die Knoten bei Vetreria Bosco sind Aufträge, Artikel, Chargen, Materialien, Maschinen, Abschnitte, Formen, Personen, Schichten, Fehler, Arbeitsaufträge, Dokumente und Kunden. Die Kanten sind die Beziehungen: Diese Charge wurde auf diesem Abschnitt hergestellt, aus dieser Scherbencharge, von dieser Crew, unter dieser Revision dieser Arbeitsanweisung, und sie hat diese Fehler produziert, die von diesem Inspektor an dieser Station gefunden wurden.

Das MES hat die meisten dieser Fakten bereits, und das ist der Teil, der Menschen überrascht, die noch nie eines geöffnet haben: Die Daten fehlten nie. Was fehlte, war die Fähigkeit, von einer Tatsache zur anderen zu gehen, ohne dass ein Mensch den Faden trägt. In einer relationalen Datenbank liegen die Fakten in Tabellen, und das Verknüpfen von drei Tabellen ist eine Abfrage, die jemand schreiben muss. In einem Graph liegen sie als Beziehungen, und das Verknüpfen ist das, was die Struktur tut.

Die Hierarchie, die die Anlage bereits hat, ISA-95, beantwortet eine andere Frage. Sie sagt dir, wo etwas hingehört: Dieser Abschnitt ist Teil dieser Linie, die Teil dieses Standorts ist, der Teil dieses Unternehmens ist. Das ist ein Baum, und ein Baum ist sehr gut für Eigentum und sehr schlecht für Ursache, weil Ursache das Eigentum nicht respektiert. Der Fehler ist auf dem Abschnitt, der Kühlkreislauf wurde unter einem Arbeitsauftrag gereinigt, der Arbeitsauftrag zitiert ein Verfahren, das Verfahren wurde 2019 überarbeitet, die Revision änderte die empfohlene Ventilposition, und der Techniker, der die Reinigung durchführte, war auf der Revision von 2016 geschult worden. Jedes dieser Dinge gehört zu einem anderen Zweig des Baumes. Der Graph ist die einzige Struktur, in der sie benachbart sind.

![Diagramm](../../assets/diagrams/d21-knowledge-graph.DE.svg)

Die Relation, die die Antwort bei Vetreria Bosco trug, war nicht die interessante. Es war eine schlichte Kante zwischen einem Arbeitsauftrag und einem Abschnitt, mit einem Datum darauf, und der Grund, warum sie nie verwendet wurde, ist, dass niemand jemals eine Frage stellen musste, die von Qualität zur Instandhaltung und zurück in weniger als einem Tag kreuzte. Der Qualitätsmanager fragte die Instandhaltung, die Instandhaltung fragte den Techniker, der Techniker erinnerte sich, den Kreislauf gereinigt zu haben, aber nicht das Ventil, und die Antwort starb im Korridor zwischen zwei Abteilungen, die vierzig Meter voneinander entfernt sind.

Ein Graph ist ein Gedächtnis von Relationen, und Relationen sind, wo Ursachen leben. Dieser Satz ist das gesamte technische Argument, und alles andere in diesem Kapitel ist eine Konsequenz daraus.

Die Industrie hat einen zweiten Namen für dieselbe Idee, angewendet auf die Rohrleitungen statt auf die Frage. Sie nennt es Data Fabric: eine semantische Schicht über den bereits existierenden Systemen, sodass der Historiker, das MES, das Instandhaltungssystem und das ERP sich als eine Menge von Dingen und eine Menge von Relationen präsentieren, anstatt vier Vokabularen und einem Ordner mit Exporten. Das Fabric ist kein Produkt, das man installiert und vergisst. Es ist die Vereinbarung darüber, wie etwas genannt wird, aufrechterhalten von jemandem, was der unglamouröseste Job in der Anlage ist und derjenige, der entscheidet, ob irgendetwas davon funktioniert.

## Der Prozess, der nicht aufgeschrieben wurde

Das zweite, was der Graph hält, ist der Prozess, wie er tatsächlich ausgeführt wird, was nicht der Prozess im Verfahren ist.

Dies ist die Arbeit, die die Industrie Prozessintelligenz nennt, und sie beginnt mit einem Ereignisprotokoll: jeder Scan, jede Unterschrift, jeder Start und Stopp, mit einem Zeitstempel und einer Person angehängt. Das Protokoll existiert bereits, weil das MES es schreibt, und niemand liest es als Ganzes, weil das Lesen als Ganzes ein Diagramm mit vierhundert Feldern hervorbringt, das kein Mensch nutzen kann.

Als der Agent das Protokoll bei Vetreria Bosco las, fand er, dass der Prozess, wie er ausgeführt wird, 38 Prozent mehr Schritte hat als der dokumentierte Prozess. Ein Teil davon ist Verschwendung: ein doppelter Scan am Palettierer, den ein Vorgesetzter 2020 eingeführt hat, um einen Etikettierfehler zu fangen und nie entfernt hat; eine manuelle Neugewichtung am Kalten Ende, die eine Waagenablesung dupliziert; eine zweite Unterschrift auf einem Dokument, das seit einer Prüfung 2018 keine zwei Unterschriften mehr erfordert.

Und ein Teil davon ist das Gegenteil von Verschwendung. Es ist der Teil des Prozesses, der die Qualität trägt, getan von Menschen, die ihn erfunden haben, weil er funktionierte, und nirgendwo aufgeschrieben.

Das klarste Beispiel ist der Inspektor am Kalten Ende. Das Verfahren sagt: Inspektiere die erste Palette nach jedem Rüstvorgang, probiere ein Glas von fünfzig, notiere den Fehlercode. Was der Inspektor tatsächlich tut, und was das Protokoll als einen kleinen Umweg in der Scan-Sequenz zeigt, ist, einmal pro Stunde die Länge des Lehrs zu gehen und die dritte Walze mit einem Messingstab anzuklopfen, lauschend. Die Walze ist die, die die Gläser aus dem Glühtunnel trägt, und wenn ihr Lager zu versagen beginnt, verlangsamt sie sich um ein paar Umdrehungen pro Minute, und die Gläser beginnen sich um einen Bruchteil eines Millimeters zu verziehen, und der Inspektor hört es zwei Tage bevor der Messwert es sieht. Er macht es seit elf Jahren. Es erscheint in keinem Verfahren. Wenn er in den Ruhestand geht, wird es verschwinden, und die Anlage wird nicht wissen, was sie verloren hat, bis zur ersten schlechten Woche.

Eine Prozesskarte, die nur Verschwendung entfernen würde, hätte diesen Gang gelöscht, weil ein Gang ohne Scan am Ende wie nichts aussieht. Der Graph behält ihn, weil der Graph aufzeichnet, was passiert ist, statt was hätte passieren sollen, und der Unterschied zwischen diesen beiden ist, wo das wirkliche Wissen einer Anlage lebt.

## Die Frage in einem Satz

Die dritte Veränderung ist die kleinste zu beschreiben und die größte, mit der zu leben ist: Die Anlage hörte auf, Berichte zu verlangen, und begann, Fragen zu stellen.

Früher war das Ritual monatlich. Jemand im Büro führte eine Abfrage durch, exportierte sie, erstellte eine Datei, formatierte ein Diagramm und präsentierte es bei einem Treffen, bei dem die ersten zehn Minuten damit verbracht wurden, festzustellen, was die Zahlen bedeuteten, und die nächsten zwanzig damit, darüber zu streiten, ob sie richtig waren. Der Bericht war ein Ziel. Er wurde einmal entworfen, für eine Frage, die jemand 2019 hatte, und er wurde jeden Monat weiter erstellt, weil er existierte.

Jetzt stellt Bianchi eine Frage auf Italienisch, in der Sprache, die sie an der Kaffeemaschine verwenden würde, und erhält eine Antwort mit ihrem Gang dabei. Kein Dashboard: eine Seite, mit drei Sätzen oben, einem Diagramm, das die Frage erfordert, und einer Liste dessen, was geprüft und für nichtig befunden wurde. Wenn sie am Donnerstag eine andere Frage stellt, erhält sie eine andere Seite, und die Seite wird weggeworfen, weil die Seite nie der Punkt war. Der Punkt war die Antwort, und die Antwort war für eine Person, an einem Tag, über eine Entscheidung.

Das ist es, was es bedeutet zu sagen, dass ein Dashboard eine Ausgabe und kein Ziel ist. Das Business-Intelligence-Tool, das die Anlage bereits besitzt, Power BI, ist noch im Gebäude, und es ist noch nützlich, und es ist jetzt das, worauf der Agent schreibt, wenn jemand eine Ansicht benötigt, die jeden Morgen für einen Monat angesehen wird. Der Unterschied ist, wer sie erstellt. Eine Ansicht, die vierzig Mal im Jahr genutzt wird, ist einen Nachmittag der Zeit eines Analysten wert. Eine Ansicht, die einmal genutzt wird, ist vier Sekunden wert, und vier Sekunden sind es, was es jetzt kostet.

Die generierte Seite hat eine Eigenschaft, die der alte Bericht nicht hatte, und sie ist der Grund, warum die Anlage ihr vertraut: Sie zeigt die Frage, die sie beantwortet hat. Wenn Bianchi fragt, warum der Ausschuss im März gestiegen ist, sagt die Seite *Ausschuss, Abschnitt drei, März, gegen Februar und gegen denselben Artikel im Januar*, und wenn sie etwas anderes wollte, kann sie in der ersten Zeile sehen, dass sie etwas anderes gefragt hat. Ein Bericht verbirgt seine Frage. Eine generierte Antwort kann das nicht, weil die Frage das Einzige ist, was sie gemacht hat.

Um zwanzig vor sechs am selben Dienstag stellt das Verkaufsbüro eine eigene Frage, und es ist die Art, die früher einen Tag gekostet hat. Ein Kunde in Verona möchte wissen, ob die zwölftausend Trinkbecher auf Bestellung eine Woche früher kommen können, weil eine Hotelöffnung verschoben wurde. Die alte Route ist ein Telefonanruf zum Werk, ein Gang zur Glaskabine, ein Blick auf den Zeitplan, ein zweiter Telefonanruf und ein Versprechen, das auf der Grundlage dessen abgegeben wird, was der Planer auf einem Bildschirm sehen kann. Die neue Route ist ein Satz, der in ein Feld getippt wird, und die Antwort kommt in neun Sekunden zurück, mit dem Gang dabei: Die Bestellung kann um vier Tage verschoben werden, nicht um sieben, weil der bernsteinfarbene Lauf am vierundzwanzigsten durch den Farbwechsel fixiert ist, und der einzige Weg, die anderen drei Tage zu gewinnen, ist, die Lieferung zu teilen, was das Lager des Kunden nicht akzeptieren wird, weil es nur eine Laderampe hat.

Der Verkaufsleiter liest es, ruft den Kunden an und sagt vier Tage. Er weiß nicht, wie das Werk es weiß. Er muss es nicht wissen. Was er braucht, ist, dass die Antwort mit einem Grund kam, den er am Telefon wiederholen kann, und dass der Grund derselbe ist, den das Werk geben würde, wenn der Ingenieur des Kunden in einer Stunde zurückrief und eine schwierigere Frage stellte.

Das ist die praktische Bedeutung des natürlichen Sprachzugangs zu einer Fabrik, und es ist viel langweiliger, als der Ausdruck vermuten lässt. Niemand chattet mit der Fabrik. Ein Mann stellt eine Frage, die er immer gestellt hat, und erhält eine Antwort in Sekunden statt in einem Tag, und die Antwort ist kein Absatz Prosa, sondern ein Gang mit Zahlen darauf.

## Zwei Karten

Die Idee, dass eine Relation Beweis sein kann, ist älter als die Software um anderthalb Jahrhunderte, und sie kam zweimal im selben Jahrzehnt an, in zwei Städten, in zwei Formen, die noch immer die zwei Formen des Arguments sind.

In London, im Spätsommer 1854, tötete ein Choleraausbruch mehr als fünfhundert Menschen in Soho in zehn Tagen. Die akzeptierte Theorie war Miasma: Krankheit, die durch schlechte Luft übertragen wird. John Snow, ein Arzt, der Jahre mit den Anästhesieeigenschaften von Äther und Chloroform verbracht hatte, glaubte nicht daran, und er tat etwas, was ein Graph tut: Er zeichnete die Relationen. Er markierte die Todesfälle auf einer Karte der Straßen, und er markierte die Pumpen, und die Markierungen ergaben eine Form. Die Todesfälle häuften sich um die Pumpe in der Broad Street, und sie wurden dünner, je weiter die Entfernung von ihr wuchs, und wo sie nicht dünner wurden, gab es einen Grund. Die Arbeiter in der Brauerei in der Broad Street wurden weitgehend verschont, und die Brauerei hatte einen eigenen Brunnen. Das Arbeitshaus in der Poland Street hatte seine eigene Pumpe, und seine Insassen starben in einer niedrigeren Rate. Eine Witwe in Hampstead starb, und sie hatte den Geschmack des Wassers aus der Broad Street gemocht und es sich hatte bringen lassen.

Snow stoppte den Ausbruch nicht. Der Griff der Pumpe in der Broad Street wurde am achten September entfernt, auf Anweisung des Gemeindevorstands, und zu diesem Zeitpunkt war die Epidemie bereits im Rückgang, und der Rückgang wird seitdem von beiden Seiten beansprucht. Was Snow tat, war etwas anderes und Dauerhafteres: Er machte eine Relation sichtbar, und er ließ die konkurrierende Erklärung einen Preis zahlen. Die Miasma-Theorie konnte nicht sagen, warum die Brauerei verschont blieb. Die Wasserkonnte es.

Sieben Jahre zuvor, in Wien, hatte Ignaz Semmelweis dasselbe mit einer Tabelle statt einer Karte getan. Im Allgemeinen Krankenhaus, der ersten Geburtsklinik, besetzt von Medizinstudenten, die von der Leichenschau auf die Station kamen, lag die Sterblichkeitsrate durch Kindbettfieber mehrere Male höher als in der zweiten Klinik, besetzt von Hebammen. Semmelweis suchte nach dem Unterschied, und der Unterschied war nicht die Luft, die Überbelegung oder das Klima, weil diese auf beiden Seiten des Korridors gleich waren. Der Unterschied war das, was die Studenten an ihren Händen trugen. Im Mai 1847 befahl er ihnen, sich in chloriertem Kalk zu waschen, und die Sterblichkeit in der ersten Klinik fiel von etwa 18 Prozent im April auf etwa 1 Prozent im August. Er wurde ignoriert, dann bekämpft, dann entlassen, und er starb mit siebenundvierzig in einer Anstalt.

Beide Männer taten dasselbe, und es ist das, worum es in diesem Kapitel geht. Sie sammelten nicht mehr Daten. Sie verbanden die Daten, die sie hatten, entlang einer Relation, die niemand zu ziehen gedacht hatte: ein Todesfall zu einer Straße, ein Todesfall zu einer Station, eine Station zu einer Praxis. Die Relation war die Entdeckung.

## Der Einwand

Der Einwand ist der, den jeder Statistiker im Raum machen wird, und er verdient es, laut gemacht zu werden.

Ein Graph wird dir eine Geschichte finden. Gib ihm genug Kanten und genug Zeit, und er wird einen Ausschussanstieg mit einem Instandhaltungsauftrag verbinden, und auch mit der Mondphase, und die Verbindung zum Instandhaltungsauftrag wird genauso überzeugend aussehen wie die Verbindung zum Mond, weil beide Linien sind, die zwischen zwei Punkten gezogen werden. Die Anlage wird dann auf die Geschichte handeln, und die Geschichte wird falsch sein, und die Falschheit wird schwerer zu vertreiben sein als Unwissenheit, weil sie ein Diagramm haben wird.

Dies ist das stärkste Argument gegen alles in diesem Kapitel, und die Antwort ist nicht, dass der Graph vorsichtig ist. Die Antwort ist, dass der Graph verpflichtet ist, vier Dinge jedes Mal zu zeigen, und drei davon sind nicht die Antwort.

Das erste ist die Konfidenz, und sie ist keine Dekoration. Die 0,58 neben dem Instandhaltungsereignis ist eine Aussage darüber, wie viel der Varianz die Relation erklärt, und sie wird berechnet, und sie ist manchmal falsch, und sie ist immer noch besser als ein Satz in einer Besprechung, der keine Zahl trägt.

Das zweite sind die Alternativen, rangiert, mit ihren eigenen Konfidenzen, sodass die Person, die liest, sehen kann, dass der Scherben in Betracht gezogen und mit 0,21 rangiert wurde, anstatt ignoriert zu werden. Eine einzelne Antwort ist eine Behauptung. Eine rangierte Liste ist ein Argument.

Das dritte ist die Negativaufzeichnung: Was geprüft und für nichtig befunden wurde. Luftfeuchtigkeit, der Sandlot, der Lehr, der Formensatz, die Schichten des neuen Bedieners. Diese Liste ist der wertvollste Teil der Seite und der Teil, den ein menschlicher Bericht nie enthält, weil ein menschlicher Bericht beschreibt, was der Autor glaubt, und nicht, was der Autor ausgeschlossen hat.

Das vierte ist die Anforderung, dass jede Ursache bei einem Knoten endet, auf den jemand handeln kann. Eine Ursache, die bei „dem Markt“ oder „dem Wetter“ endet, ist keine Erkenntnis; sie ist ein Achselzucken mit einem Diagramm. Das Instandhaltungsereignis endet bei einem Ventil, und ein Ventil kann eingestellt werden, und ein Verfahren kann korrigiert werden, und ein Durchflussmesser kann für 1.400 € gekauft werden, was die Anlage im April getan hat.

Diese vierte Eigenschaft hat in der Industrie einen Namen, und der Name ist präskriptive Analytik, was eine große Phrase für den Satz ist, der auf *warum* kommt. Die Diagnose ist an sich nichts wert. Was die Anlage im April kaufte, war nicht das Wissen, dass der Kühldurchfluss niedrig war; es waren vier Maßnahmen mit einem Preis und einem Verantwortlichen, in der Reihenfolge, in der sie ergriffen werden sollten, und die letzte davon war eine Bestellung, die eine Person unterzeichnete.

Es gibt eine Grenze, und es ist ehrlich, sie zu benennen. Der Graph weiß, was die Anlage aufgezeichnet hat. An der Grenze des Unternehmens wird er blind: der Ofen des Scherbenprozessors, die Waschanlage des Sandsteinbruchs, das Lager des Kunden. Wenn die Ursache dort draußen lebt, kann der Graph nur sagen, dass die eigenen Variablen der Anlage die Varianz nicht erklären, und ein Rest von 0,15, der *nicht hier* sagt, ist eine nützliche Antwort, und es ist nicht dasselbe wie eine Antwort.

## Der Gang

Bianchis vierzig Sekunden änderten eine Ventileinstellung, eine Verfahrensrevision und eine Bestellung, und der Ausschuss der Anlage im April betrug 1,9 Prozent gegenüber 3,4 im März, was bei 2.000 Gläsern pro Stunde etwa 250.000 Gläser pro Jahr sind, die nicht mehr doppelt hergestellt werden.

Aber die Zahl ist nicht der Grund, warum ich ein Kapitel darüber verbracht habe. Der Grund ist die Form der Frage. Seit dreißig Jahren kann die Fabrik *was* und *wann* und *wie viel* beantworten, und sie hat sie mit einer Kompetenz beantwortet, die dieses Buch mit großem Raum bewundert hat. *Warum* war die Frage, die sie nicht beantworten konnte, weil warum keine Spalte ist. Es ist ein Pfad, und ein Pfad besteht aus Relationen, und die Relationen waren immer da, in elf Systemen, und warteten auf etwas, das sie gehen konnte.

Was der Agent hinzufügte, war keine Intelligenz im Sinne, den die Broschüren meinen. Es war die Geduld, einen Pfad von elf Kanten in vierzig Sekunden zu gehen, ohne bei Kante vier gelangweilt zu werden, und die Disziplin zu sagen, wie sicher es war, als es ankam.

Es gibt noch eine Sache, die der Gang hervorbrachte, und es ist das, was zum nächsten Kapitel führt. Als Bianchi ihre Frage stellte, kam die Antwort auf einem Bildschirm in einem Büro an, um Viertel nach neun, und sie las sie mit zwei freien Händen, weil sie nichts hielt. Der Mann, der ihr dasselbe in elf Sekunden hätte sagen können, stand an Abschnitt drei mit einem Messingstab in der Hand, klopfte die dritte Walze des Lehrs ab, lauschte auf ein Lager, und er trug Handschuhe.

Der Graph ist unsichtbar. Der Bediener muss ihn sehen, mit beiden Händen frei, vor der Maschine stehend, die er beschreibt.
