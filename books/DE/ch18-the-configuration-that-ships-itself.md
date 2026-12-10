# Kapitel 18 --- Die Konfiguration, die sich selbst versendet

Die Linie bei Elmec läuft bereits um 6:55 Uhr an einem Mittwochmorgen, und die ersten vier Einheiten darauf sind nicht dasselbe Produkt.

Sie sehen von der Tür aus gleich aus. Ein Leistungsregler ist eine graue Box in Schuhkartongröße mit einer Klemmleiste an einem Ende und einem Lüfter am anderen, und aus sechs Metern Entfernung könnte niemand einen vom anderen unterscheiden. Aus der Nähe sind es vier verschiedene Dinge. Einheit eins hat ein 48-Volt-Modul und einen kodierten Stecker für das Kabelbaum eines deutschen Kunden. Einheit zwei ist dieselbe Platine mit einem 24-Volt-Modul und einer anderen Kodierung, für einen Maschinenbauer in Vicenza. Einheit drei hat das vergossene Gehäuse für eine Schienenanwendung, weshalb es länger dauert, sie zu bauen, und weshalb sie nicht geöffnet werden kann. Einheit vier ist eine Variante, die im März eingeführt und im September wieder zurückgezogen wird, weil das Produkt des Kunden, in das sie eingebaut wird, einen Lebenszyklus von achtzehn Monaten hat und dies die zweite Hälfte davon ist.

Nadia Corrà leitet den Betrieb bei Elmec, und zu dieser Stunde steht sie am Kitting-Ende mit einem Ausdruck der Tagesfolge und einer Tasse Kaffee, den sie nicht austrinken wird. Die Folge ist das wichtigste Dokument auf der Linie, wichtiger als jede Arbeitsanweisung, weil die Linie gemischte Modelle produziert und die Reihenfolge der Einheiten darüber entscheidet, ob sie fließt oder stockt. Die Schieneinheit braucht vierzig Sekunden länger als die deutsche. Sie benötigt auch eine andere Prüfvorrichtung, und der Vorrichtungswechsel dauert neunzig Sekunden. Wenn drei Schieneinheiten hintereinander kommen, hungert die Linie an der Prüfstation aus und der Puffer vorne füllt sich. Wenn sie verteilt sind, werden die neunzig Sekunden von den Einheiten um sie herum absorbiert und niemand bemerkt es.

Die Wochenfolge umfasst 312 Einheiten, vier Varianten, drei Kunden; die heutige Scheibe davon sind 104, und sie wurde um 5:40 vom Agenten aus dem Auftragsbuch und dem Komponentenbestand erstellt. Corrà prüft sie gegen den Vorrichtungsplan an der Wand, stellt fest, dass sie stimmt, und unterschreibt oben auf dem Ausdruck mit einem Stift, was ein Ritual ist, das sie beibehält, weil der Linienleiter gerne eine Unterschrift auf Papier sieht, obwohl die Folge auf dem Bildschirm ist.

Um 14:12 fällt Einheit SN-8842 im Finaltest durch, und Elisa Marchetti, die seit vier Jahren die Prüfstation bedient, braucht etwa neun Sekunden, um zu sehen, warum.

## Ein Produkt, vier Produkte

Assemble-to-order ist die Produktionsform, die die Elektronikindustrie erfunden und dann auf alles andere exportiert hat, und ihre Logik ist es wert, klar ausgesprochen zu werden, weil sie die Logik der meisten Güter in einem modernen Haus ist.

Das Unternehmen baut nicht nach einer Prognose für Fertigwaren, weil ein fertiger Regler für einen deutschen Kunden für einen Schienenkunden wertlos ist. Es baut Module auf Lager und montiert die fertige Einheit, wenn der Auftrag eintrifft, aus einer Konfiguration, die der Kunde gewählt hat. Die Konfiguration ist eine kurze Liste: Spannung, Steckercodierung, Gehäuse, Beschichtung, Firmware-Version, Etikett. Vier Varianten im aktuellen Buch, und die Zahl könnte vierzig sein, wenn die Vertriebsabteilung ihren Willen hätte, und der Grund, warum es vier sind, ist, dass jede Variante etwas kostet: an Rüstzeit, an Prüfvorrichtungen, an Schulung und an dem Risiko, dass eine Einheit die falsche bekommt.

Die Konfiguration lebt im ERP, als eine Reihe von Optionen, die an eine Auftragszeile angehängt sind. Die Linie liest nicht das ERP. Die Linie liest eine Arbeitsanweisung, und die Arbeitsanweisung muss die Konfiguration übersetzen in das, was eine Person mit ihren Händen tut: dieser Stecker, dieses Drehmoment, diese Firmware, dieser Test, dieses Etikett. Die Übersetzung ist der Ort, an dem Configure-to-Order-Werke leben oder sterben. Wenn die Anweisung Kodierung A sagt und der Behälter Kodierung B enthält, wird die Einheit korrekt nach der falschen Spezifikation gebaut, und sie wird jeden Test bestehen, der nicht die Kodierung prüft, und sie wird beim Kabelbaum des Kunden sechs Wochen später auf eine Weise fehlschlagen, die einen Rückruf kostet.

![Diagram](../../assets/diagrams/d18-variant-config.DE.svg)

Das zweite, was diese Produktionsform auszeichnet, ist die Genealogie. In einer Glashütte reicht die Rückverfolgbarkeit auf Chargenebene. Bei einem Regler wird der Auditor des Kunden fragen, welches Leistungsmodul in die Seriennummer 8842 eingebaut wurde, und die Antwort muss eine Seriennummer sein, nicht ein Los, weil die Module vom Lieferanten serielnummeriert sind und der Rückruf des Lieferanten, wenn er kommt, in Seriennummern spezifiziert ist. Also trägt jede Einheit einen Datensatz: die Seriennummer der Platine, die Seriennummer des Moduls, den Chargencode des Steckers, die Firmware-Version, die Testergebnisse, den Bediener, das Datum. Dieser Datensatz ist das Gedächtnis des Produkts, und es ist das Einzige, was zwischen einer fehlerhaften Komponente und einem Rückruf von allem steht.

Das dritte ist der Wandel. Das Produkt lebt achtzehn Monate. In dieser Zeit durchläuft die Platine drei Revisionen, die Firmware fünf, der Stecker zwei, und der Kunde ändert das Etikett zweimal. Jede Änderung ist eine ECN, und jede ECN hat eine Gültigkeit: ab dieser Seriennummer vorwärts, oder ab diesem Datum, oder wenn der alte Bestand aufgebraucht ist. Die Linie muss die alte Version und die neue Version in derselben Schicht bauen, manchmal in derselben Stunde, und die Anweisung auf dem Bildschirm muss für die Einheit vor dem Bediener richtig sein, nicht für die, die vor zehn Minuten dort war.

Die Qualitätsregel ist Teil der Konfiguration, was der Teil ist, den die Zeichnungen nie zeigen. Die deutsche Variante wird mit 1.500 Volt getestet und auf die Kodierung des Steckers geprüft. Die Schieneinheit bekommt denselben Test plus einen Vibrationssweep und eine Röntgenprüfung auf Hohlräume in der Vergussmasse, an drei Punkten pro Einheit. Die Vicenza-Variante lässt den Vibrationstest weg und fügt einen vierstündigen Burn-in hinzu, weil die Maschine, in die sie eingebaut wird, heiß läuft. Eine Einheit, die nach der falschen Regel getestet wurde, ist keine Einheit mit einem Defekt. Sie ist eine Einheit mit einem fehlenden Nachweis, und der fehlende Nachweis ist das, was ein Auditor sechs Monate später findet, auf einem Datensatz, der besagt, der Test sei durchgeführt worden, weil der durchgeführte Test der falsche war.

Und das vierte ist das Gleichgewicht. Eine gemischte Linie wird über die Folge hinweg ausgeglichen, nicht innerhalb der Einheit. Einhundertvier Einheiten in einer Schicht von siebeneinhalb Stunden sind eine alle vier Minuten und zwanzig Sekunden, und das ist der Takt. Aber die Varianten kosten nicht die gleiche Anzahl Sekunden: die Schieneinheit braucht vierzig Sekunden länger als die deutsche, und ihr Vorrichtungswechsel dauert neunzig Sekunden mehr. Drei Schieneinheiten hintereinander und die Linie frisst den Puffer der Einheiten um sie herum; verteilt sie und der Durchschnitt hält. Dies ist ein Planungsproblem, kein Arbeitsstudienproblem, und es ist der Grund, warum der Ausdruck der Folge bei Elmec eine Unterschrift hat.

## Die falsche Kodierung

Einheit SN-8842 ist eine Schieneinheit, und der Kabelbaum wird nicht einrasten. Marchetti drückt ihn einmal, sieht sich den Stecker an und sieht noch einmal hin, weil der Stecker die falsche Form hat. Nicht kaputt: falsch. Die Kodierung auf dem Gehäuse ist ein Paar geformter Rippen, die nur den richtigen Stecker hereinlassen, und die Rippen auf dieser Einheit sind in der Position, die der deutschen Variante gehört.

Sie nimmt die Einheit von der Vorrichtung und trägt sie zum Kitting-Ende, wo die Rolle mit den Steckern noch im Regal steht, mit dem Etikett nach außen. Das Etikett sagt CN-5518, Kodierung B, 312 Stück, heute Morgen um 06:40 Uhr erhalten. Die Arbeitsanweisung für die Schieneinheit sagt Kodierung A. Der Behälter im Regal ist an der Position, wo Kodierung A hingehört, und er ist seit 06:40 Uhr dort, und er versorgt die Linie seit 07:10 Uhr.

Corrà ist in neunzig Sekunden an der Prüfstation, weil Marchetti sie über die interne Leitung angerufen und vier Worte gesagt hat: „Falsche Kodierung. Ganze Rolle.“

„Stoppt die Linie“, sagt Corrà.

Der Linienleiter stoppt die Linie. Das Förderband läuft noch ein paar Sekunden leer und stoppt dann, und der Klang einer gestoppten Linie in einer Elektronikfabrik ist der Klang von einem Dutzend Menschen, die atmen, und einem Lüfter.

„Wo sind die Sendungen?“

„Zwei auf der Rampe“, sagt der Supervisor. „Vicenza und die deutsche. Die Schieneinheit geht Freitag.“

„Niemand rührt sie an.“

Um 14:13 arbeitet der Agent bereits, und was er in den nächsten fünfundzwanzig Minuten tut, ist der Grund, warum dieses Kapitel existiert.

Das Erste ist die Rückverfolgung. Die Rolle CN-5518 kam um 06:40 Uhr an und wurde um 06:55 Uhr kommissioniert, und jede Einheit, die einen Stecker daraus verwendet hat oder kommissioniert ist, um einen zu verwenden, ist über einen Genealogie-Datensatz mit dem Los verknüpft, der im Moment der Montage und nicht im Moment des Versands geschrieben wird. Der Agent geht den Link in beide Richtungen: vom Los zu den Einheiten, von den Einheiten zu den Aufträgen, von den Aufträgen zu den Kunden und von den Einheiten zu den zwei Paletten auf der Rampe. Es dauert elf Minuten und ergibt eine Liste von 312 Einheiten: 210, die noch nicht die Montagestelle erreicht haben und aus dem Lager neu kommissioniert werden können, 40, die gebaut sind und nachgearbeitet werden können, und 62, die im Schienengehäuse vergossen sind und ohne Zerstörung nicht geöffnet werden können.

Das Zweite ist die Sperre. Um 14:14 werden die beiden Sendungen auf der Rampe gesperrt, und das Versandsystem weigert sich, die Lieferscheine zu drucken, und eine Nachricht geht an das Telefon des Lagerleiters, weil eine Sperre, die nur in einer Datenbank existiert, eine Sperre ist, die ein Gabelstaplerfahrer durch Hilfsbereitschaft aufheben kann.

Renzo, der das Lager leitet, ist um 14:16 an der Rampe mit den Lieferscheinen in der Hand und einem Ausdruck, den Corrà schon einmal gesehen hat, nämlich dem Ausdruck eines Mannes, dessen LKW für vier Uhr gebucht ist und dem gesagt wurde, dass der LKW nicht fährt.

„Zwei Stunden“, sagt er. „Ich kann sie zwei Stunden halten.“

„Du kannst sie halten, bis die Qualität sie freigibt.“

„Und wenn die Qualität Mittagspause macht?“

„Dann warten sie, bis die Qualität mit dem Mittagessen fertig ist.“

Das Dritte ist die Substitution. Es gibt Bestand des richtigen Steckers, Los CN-5502, genug für 210 Einheiten, und der Agent rüstet die Linie daraus um und stellt die Tagesfolge neu zusammen, sodass die bereits gebauten Einheiten zuerst wieder durch die Prüfstation kommen, weil der Test ist, was die Substitution beweist, und das Lieferdatum des Kunden hängt vom Test ab, nicht vom Bau.

Das Vierte ist das Telefon. Drei Kunden werden zwischen 14:26 und 14:31 angerufen, und keiner bekommt eine Geschichte erzählt. Dem deutschen Kunden wird gesagt, dass zwei Paletten gehalten werden, dass die Einheiten neu getestet und am Freitag statt Donnerstag versandt werden, und dass der Fehler ein Stecker ist, der nicht mit ihrem Kabelbaum zusammenpasst, was der Fehler ist, den sie bei ihrer Wareneingangsprüfung gefunden hätten. Dem Kunden in Vicenza wird dasselbe gesagt, mit einem Datum. Dem Schienenkunden wird gesagt, dass 62 Einheiten Schrott sind und neu aufgebaut werden, und dass sich das Datum um vier Tage verschiebt, und dass der Wiederaufbau bereits auf der Linie ist.

Das Fünfte ist das Dokument. Um 14:38 geht die Arbeitsanweisung für die Schieneinheit in Revision D, mit der Kodierung, die in einem Kasten statt in einer Textzeile ausgewiesen ist, und die Wareneingangsprüfung für Stecker bekommt einen Schritt: Kodierung gegen die Arbeitsanweisung beim Wareneingang verifiziert, per Foto, bevor die Rolle ins Regal kommt. Dieser Schritt ist derjenige, der den ganzen Nachmittag verhindert hätte, und er ist der einzige Teil der Reaktion, der in einem Jahr noch wichtig sein wird.

## Was die Rückverfolgung gekostet hätte

Ein traditionelles MES hätte den Defekt erkannt, und es hätte ihn an der richtigen Stelle erkannt.

Um 14:12 wäre die fehlerhafte Einheit an der Prüfstation erfasst worden, mit einem Fehlercode, und die Einheit wäre in einen Quarantänebereich mit einem roten Etikett gegangen. Das MES hätte gewusst, dass SN-8842 fehlgeschlagen ist, und es hätte gewusst, welcher Test fehlgeschlagen ist, und es hätte einen Nichtkonformitätsdatensatz mit der Seriennummer und dem Code erstellt. Das ist das richtige Verhalten, und es ist das Verhalten, für das das Werk bezahlt hat.

Was es nicht gewusst hätte, ist das Ausmaß. Die Frage um 14:13 ist nicht *was ist mit dieser Einheit los*; es ist *welche anderen Einheiten haben denselben Stecker*, und diese Frage erfordert einen Link von einer Komponentenlosnummer zu einer Seriennummer, und der Link muss für jede Einheit existieren, und er muss in Richtung des Loses abfragbar sein. In einem Werk, wo die Genealogie im MES für die Platine und in einer Tabelle für den Stecker und in einer anderen Tabelle für das Gehäuse lebt, wird die Frage von drei Personen beantwortet, die drei Dateien öffnen und sie von Hand abgleichen, und die Antwort kommt in drei Tagen, und dann sind die Paletten bereits versandt.

Also ist die traditionelle Abfolge diese. Die Linie stoppt, der Supervisor ruft das Lager an, das Lager sagt, die Paletten seien um 14:05 Uhr rausgefahren, der Qualitätsmanager öffnet das Rückrufverfahren, und das Unternehmen verbringt die nächsten drei Tage damit, zu rekonstruieren, welche der 312 Einheiten den falschen Stecker haben, während die Kunden sie einbauen. Der Rückruf kostet 28.000 € an Fracht und Gutschriften, und er kostet etwas, das nicht in den Büchern erscheint, nämlich den Satz auf dem Lieferanten-Scorecard des Kunden, der besagt: *Eindämmung: drei Tage*.

Hier ist das Protokoll.

```
14:12:07  SN-8842 fällt Finaltest durch: Stecker rastet nicht ein, Kodierung B, WI sagt A
14:13:20  Los CN-5518, 312 Stück, erhalten 06:40; Behälterposition A, Etikett B
14:14:30  Maßnahme: beide Sendungen gehalten; Lieferscheine beim Druck blockiert
14:24:10  Genealogie abgeschlossen: 312 Einheiten; 210 neu kommissionieren, 40 nacharbeiten, 62 Ausschuss
14:25:02  Maßnahme: Linie aus CN-5502 neu kommissioniert; Nacharbeit und Wiederaufbau eingeplant
14:26:40  Anrufe: drei Kunden, 2 bis 4 Minuten jeweils; Termine schriftlich neu festgelegt
14:38:15  WI-214 Rev. D erstellt; QR-88 Rev. C fügt Kodierungsprüfung beim Wareneingang hinzu
```

Sieben Zeilen, und die dritte ist die, die die 28.000 € gerettet hat. Der Rest ist das, was ein gutes Werk tut; die Sperre ist das, was ein gutes System tut, weil die Sperre die Entscheidung ist, die in den vier Minuten zwischen der Entdeckung und dem LKW getroffen werden muss.

Der Einwand ist der, der aus dem Lager kommt, und er ist praktisch. Ein System, das einen Lieferschein blockieren kann, ist ein System, das den Umsatz des Unternehmens stoppen kann, und der Lagerleiter ist seit zwanzig Jahren in diesem Geschäft und hat gesehen, was passiert, wenn eine Software-Sperre falsch ist: ein LKW steht am Tor, die Linie des Kunden steht still, und niemand kann die Person finden, die die Sperre aufheben kann.

Die Antwort ist, dass die Sperre nicht vom Agenten freigegeben werden kann und nicht vom Lagerleiter außer Kraft gesetzt werden kann. Sie gehört dem Qualitätsmanager, dessen Name auf der Freigabe steht, und die Freigabe ist eine Unterschrift, und die Unterschrift dauert neunzig Sekunden, weil der Qualitätsmanager im Gebäude ist und ein Telefon hat. Die Sperre ist billig, weil sie in neunzig Sekunden rückgängig gemacht werden kann, und der Rückruf ist teuer, weil er überhaupt nicht rückgängig zu machen ist. Diese Asymmetrie ist dieselbe wie in der Chargenfertigung, nur in einer anderen Währung: eine gehaltene Palette kostet einen Tag, und ein ausgelieferter Defekt kostet einen Kunden.

## Die Arithmetik von 312

Die Arithmetik des Nachmittags ist klein, was genau der Grund ist, warum sie sich lohnt, weil die kleinen Zahlen die sind, die ein Werk richtig machen kann.

Die Exposition beträgt 312 Einheiten zu je 210 €, also 65.520 € an Produkt, das ersetzt werden müsste. Das ist die Zahl, die gefährdet gewesen wäre, wenn die Rückverfolgung drei Tage gedauert hätte, und die Zahl ist nicht der Verlust; sie ist die Größe der Frage.

Der Verlust ist im Nachhinein die Nacharbeit und der Ausschuss. Vierzig Einheiten werden zu je etwa 55 € nachgearbeitet, also 2.200 €, und 62 Einheiten werden zum Materialwert von etwa 90 € verschrottet, also 5.580 €, außer dass die Zahl des Agents für den Ausschuss 3.100 € beträgt, weil die meisten der 62 wiederverwertet werden: das Modul, der Kühlkörper und das Gehäuse werden abgebaut und gehen zurück ins Lager, und nur die Platine und der Stecker sind verloren. Also kostet der Nachmittag das Werk etwa 5.300 € an Nacharbeit und Ausschuss, plus die Überstunden am Freitag, um die 62 wieder aufzubauen, was im Wochenbudget liegt, weil die Linie ohnehin am Freitag laufen würde.

Das Gegenfaktische ist der Rückruf. Ein Rückruf der ausgelieferten Einheiten kostet 28.000 € an Fracht und Gutschriften, und das ist die optimistische Version, weil sie annimmt, dass die Kunden die Einheiten noch nicht eingebaut haben. Wenn sie es getan haben, umfasst die Zahl einen Techniker, einen Produktionsstopp im Werk des Kunden und die Art von Gespräch, die eine Lieferantenbeziehung verändert.

Elf Minuten Rückverfolgung gegen drei Tage. Fünftausend Euro gegen achtundzwanzigtausend. Das ist die Arithmetik, und sie ist nicht die Arithmetik einer heldenhaften Entscheidung. Sie ist die Arithmetik einer Abfrage, die beantwortet werden konnte, weil die Daten in der richtigen Form gehalten worden waren.

## Eine Maschine mit Optionen

Die Idee, dass eine Fabrik ein Produkt gemäß der Konfiguration eines Kunden aus Standardmodulen zu einem Preis und einer Geschwindigkeit zusammenbauen kann, die ein maßgefertigtes Produkt nie erreichen könnte, wird gewöhnlich auf einen Dienstag im August 1981 datiert.

Am 12. August 1981 kündigte IBM den Personal Computer, das Modell 5150, an. Es war nicht der erste Personal Computer und nicht der beste, aber es war der erste, hinter dem ein großes Unternehmen stand, und er wurde auf eine Weise gebaut, die die Fertigung veränderte. Die Maschine war eine Standardbox mit einer Reihe von Steckplätzen, und der Kunde wählte den Speicher, die Laufwerke, das Display und die Adapterkarten, und die Fabrik montierte die gewählte Kombination aus Modulen, die in großen Stückzahlen hergestellt wurden. Die Optionen waren nach heutigen Maßstäben wenige, und die Idee war enorm: Das Produkt war eine Plattform, und die Konfiguration war der Auftrag.

Drei Jahre später, 1984, gründete ein Student in Texas ein Unternehmen, das Computer verkaufte, die nach Eingang der Bestellung zusammengebaut wurden, und das Modell verbreitete sich, bis es zur Standardmethode wurde, einen Computer zu kaufen. Dells Erkenntnis war nicht der Computer. Es war die Reihenfolge: Module auf Lager halten, Auftrag entgegennehmen, Einheit bauen, versenden und die Konfiguration des Kunden als einzigen Bestand führen. Es ist dieselbe Erkenntnis wie die bei Elmec, und sie hat dieselbe Schwäche, nämlich dass ein Werk, das nach Auftrag baut, keinen Puffer an Fertigwaren hat, hinter dem es sich verstecken kann, wenn eine Komponente falsch ist. Der Puffer ist die Information.

Elmecs Regler ist ein 5150 in einer grauen Box. Die Module sind standardisiert, die Konfiguration ist der Auftrag, und das Werk hat kein Lager mit fertigen Einheiten, auf das es zurückgreifen kann, weil eine fertige Einheit für den deutschen Kunden eine tote Einheit für den Schienenkunden ist. Was es stattdessen hat, ist eine Genealogie, eine Arbeitsanweisung, die sich mit der Seriennummer ändert, und eine Qualitätsregel, die für jede Variante anders ist, weil der Test der Schieneinheit einen Vibrationsschritt umfasst, den die deutsche nicht benötigt.

Um 16:40 läuft die Linie wieder, und die Folge wurde um die 210 neu kommissionierten Einheiten und die 40, die durch die Prüfstation zurückgekommen sind, neu aufgebaut. Corrà unterschreibt einen zweiten Ausdruck, und Marchetti führt die erste Schieneinheit durch die Vorrichtung, und der Kabelbaum rastet mit einem Klick ein, den jeder im Raum hört. Die beiden Paletten auf der Rampe sind noch da, und sie werden dort bis Freitag bleiben, und der deutsche Kunde hat das Datum schriftlich.

Elektronik kann nachgearbeitet werden. Ein Stecker kommt von einer Platine, eine Platine kommt in einen Behälter, eine Einheit wird am Freitag neu aufgebaut, und der Verlust ist eine Zahl in einem Bericht und eine Lektion in einer Arbeitsanweisung.

Eine Wasserflasche kann nicht nachgearbeitet werden. Wenn etwas in einer versiegelten Flasche auf einer Palette in einem Supermarkt in Trentino falsch ist, gibt es keine Nacharbeit, keine Substitution und keinen Freitag. Es gibt einen Rückruf, ein Kamerateam und ein Telefon, das nicht aufhört zu klingeln.
