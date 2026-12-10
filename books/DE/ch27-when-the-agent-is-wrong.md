# Kapitel 27 --- Wenn der Agent falsch liegt

Die Zahl auf dem Bildschirm sagte 72,42 Millimeter, und die Spezifikation sagte 72,00 bis 72,30, und das Glas war 72,02.

Es war zwanzig vor zehn am Morgen des vierzehnten Mai, am kalten Ende der Formlinie bei Vetreria Bosco, und das Messgerät, das den Randdurchmesser jedes vierten Tumblers misst, war seit sechs Wochen auf eine Weise driftend, wie kein Messgerät jemals zugibt. Das Messgerät war nicht kaputt. Es maß genau, mit einer Konstante, die im März korrekt gewesen war und im April aufgehört hatte, korrekt zu sein, und die Konstante lebte im MES als Kalibrierungs-Offset, und der Kalibrierungs-Offset war von einem Labor in Bergamo am zweiten Mai aktualisiert und als Zertifikat an das Werk gesendet worden, das per E-Mail eingetroffen war und von einer Person abgelegt worden war.

Der Agent hielt die Charge zurück. Los 24-0514, zweiundsiebzigtausend Tumblers für eine Kette von Haushaltswarenläden, Auftrag SO-9104, Lieferfenster der fünfzehnte Mai. Der Umschlag sagt, dass ein Los außerhalb der Toleranz zurückgehalten wird, und er sagt es in einer Zeile, und die Zeile war im Jahr 2023 in einer Werkstatt von fünf Personen geschrieben worden, die alle einverstanden waren, dass ein Werk, das außertolerantes Glas an eine Einzelhandelskette liefert, verdient, was es bekommt.

Die Zurückhaltung war unter der Regel richtig und falsch bezüglich des Glases. Sie dauerte dreißig Stunden und vierzig Minuten, und sie kostete das Unternehmen sechsundvierzigtausend Euro, und sie versandte zwei Tage zu spät, und sie ist der Grund, warum dieses Kapitel existiert.

## Die dreißig Stunden

Um 09:40 Uhr markierte das Messgerät die Charge. Um 09:41 Uhr stoppte der Agent die Packstation und blockierte die Paletten am Etikettendrucker, was der billigste Ort ist, um eine Palette zu stoppen, weil nichts gedruckt und nichts versandt worden ist.

Um 10:10 Uhr stoppte das kalte Ende, und das ist der Teil, den niemand durchdacht hatte. Ein Glasofen kann nicht stoppen, also macht die Linie weiter Gläser, egal ob es einen Platz für sie gibt oder nicht. Der Versandbereich fasst etwa einen Schichtausstoß. Die zurückgehaltenen Paletten waren darin, und dahinter die Paletten, die nicht etikettiert werden konnten, und um zehn nach zehn war kein Boden mehr übrig, und die Linie stoppte mit dem Ofen bei Temperatur, was der teuerste Zustand ist, in dem eine Glashütte sein kann.

Um 11:00 Uhr sagte Elia Gatti, der um sechs gekommen war und bei seinem zweiten Kaffee war, den Satz, auf den die Überprüfung zurückkommen würde. Er sagte ihn zum Schichtleiter und zum Qualitätsbüro, und er sagte ihn auf die schlichte Art eines Mannes, der zehn Millionen Gläser angesehen hat: „Das Messgerät liest zu dick. Das Passmaß passt. Etwas stimmt nicht mit dem Messgerät.“

Er hatte recht. Das Passmaß an Station fünf ist ein Stahlring, durch den ein Glas entweder passt oder nicht, und es war jede Probe den ganzen Morgen hindurch durchgegangen, und die Probe war ein Glas von fünfzig, auf einem Blatt Papier aufgezeichnet. Niemand hatte einen Grund, dem Messgerät nicht zu glauben, weil das Messgerät das Instrument war und das Passmaß eine Gewohnheit, und weil die Person, die die beiden hätte verbinden können, am kalten Ende mit einem Clipboard stand und keinen Kanal ins System hatte.

Am nächsten Tag um 16:20 Uhr fand ein Qualitätstechniker, der vom Wartungsleiter gebeten worden war, das Messgerät zu überprüfen, der wiederum von Gatti gebeten worden war, das Zertifikat im Posteingang des Qualitätsbüros, datiert auf den zweiten Mai, mit einem neuen Offset von plus 0,02 Millimetern, während das System plus 0,40 hielt. Das System hatte zwölf Tage lang jedem Messwert vier Zehntel Millimeter hinzugefügt. Die Charge wurde um 18:10 Uhr freigegeben, händisch mit einer Rate von einem Glas von zehn nachinspektiert und am siebzehnten versandt.

Hier ist das Protokoll, wie es bei der Überprüfung gelesen wurde.

```
05-14 09:40:12  gauge GD-3 rim 72.42 > USL 72.30; lot 24-0514 held
05-14 09:40:12  confidence 0.91; sources: GD-3 (last 400 readings), spec 72.00-72.30
05-14 09:41:30  action: packing stopped; 62 pallets blocked at label print
05-14 10:10:44  dispatch area full; cold end stopped; furnace at temperature
05-15 16:20:07  certificate 2025-05-02 found: offset +0.02, system holds +0.40
05-15 18:10:00  lot released after 10 percent manual re-inspection; zero rejects
```

Sechs Zeilen, und die vierte ist die, die den Tag kostete. Der Agent stoppte nicht das kalte Ende. Das Werk stoppte das kalte Ende, weil es keinen Platz für das Glas gab, und die Entscheidung, die Linie weiterlaufen zu lassen, war niemandes, weil niemand gefragt worden war.

Die Arithmetik ist es wert, verfolgt zu werden, weil sie die Arithmetik jeder schlechten Entscheidung in diesem Buch ist.

Vierundzwanzig Stunden eines gestoppten kalten Endes sind 48.000 Gläser zu 0,42 Euro Beitragsmarge, das sind 20.160 Euro. Die manuelle Nachinspektion von 72.000 Gläsern, Überstunden, über zwei Schichten, sind 6.900 Euro. Zwei LKW zu Prämienraten, um zwei Tage aufzuholen, sind 4.300 Euro. Der Kundengutschrift für das verpasste Lieferfenster sind 12.000 Euro, was großzügig von ihnen ist und von einem Verkaufsdirektor ausgehandelt wurde, der es nicht genoss. Zwei Rüstungen aus der Reihe, um den Zeitplan hinter der gestoppten Linie zu füllen, sind 2.520 Euro. Die Gesamtsumme ist 45.880 Euro, und der Incidentbericht rundete sie auf 46.000 Euro, was die Zahl ist, die zum Eigentümer ging und die Zahl, die dieses Kapitel verwenden wird.

## Drei Fehler, eine Form

Der erste Instinkt des Werks in der Woche danach war zu sagen, der Agent habe versagt. Das hatte er nicht. Er hatte genau das getan, was ihm gesagt worden war, mit einer Tatsache, die falsch war, und die Tatsache war falsch in einem System, das niemand überprüft hatte. Das ist ein Versagen der Informationen des Werks, und der Agent war der Ort, an dem es zutage trat, was nicht dasselbe ist wie der Ort, an dem es begann.

Um zu sehen, warum diese Unterscheidung wichtig ist, hilft es, sich drei Fehler anzusehen, bei denen die Software ebenfalls das tat, was ihr gesagt worden war, und wo die Kosten nicht 46.000 Euro betrugen.

Zwischen 1985 und 1987 verletzte eine Bestrahlungsmaschine namens Therac-25 sechs Patienten in den USA und Kanada, und mindestens drei von ihnen starben. Die Maschine hatte zwei Modi, einen Niedrigenergie-Elektronenmodus und einen Hochenergie-Röntgenmodus, und einen Drehteller, der das richtige Ziel in den Strahl drehte. Bei bestimmten Sequenzen, wenn ein Bediener die Verordnung schnell änderte, akzeptierte die Software die Änderung, bevor der Drehteller sich bewegt hatte, und die Maschine lieferte einen Hochenergie-Elektronenstrahl ohne den Verbreiter, der ihn sicher machte, und der Patient erhielt eine Dosis, die viele Male die beabsichtigte war. Die Konsole zeigte einen Code an, und der Code war einer, den die Bediener schon gesehen hatten, und die eigene Nachricht der Maschine sagte *Störung* und erlaubte dann, bei einigen Gelegenheiten, die Behandlung fortzusetzen.

Das Detail, das die Therac-25 zu einer Fallstudie statt zu einem Unfall machte, ist, dass die frühere Maschine, die Therac-20, Hardware-Verriegelungen hatte, die denselben Fehler unmöglich machten. Die Verriegelungen wurden von der 25 entfernt, weil die Software es jetzt handhaben sollte. Die Software war für die 20 geschrieben worden, wo die Verriegelungen existierten, und sie erbte die Annahme, ohne den Schutz zu erben.

Im Oktober 2018 und März 2019 stürzten zwei Boeing 737 MAX Flugzeuge ab, Lion Air Flug 610 von Jakarta und Ethiopian Airlines Flug 302 von Addis Abeba, und 346 Menschen starben. Das beteiligte System hieß MCAS, und sein Zweck war es, ein Flugzeug mit großen, nach vorne montierten Triebwerken im Nicken wie das Flugzeug verhalten zu lassen, das es ersetzte. MCAS las einen einzigen Anstellwinkelgeber. Wenn dieser Geber fehlschlug, drückte das System die Nase wiederholt nach unten, und die Piloten konnten nicht sehen, was es tat, weil es kein Licht im Cockpit gab, das MCAS sagte, und sie waren nicht darin geschult worden, und das Handbuch beschrieb es nicht. Sie reagierten mit der Abschaltung des Höhenruder-Trimmens, wie sie es gelernt hatten, und das System kam zurück.

Am ersten August 2012, am New Yorker Aktienmarkt, stellte ein Makler namens Knight Capital neue Software auf acht Servern bereit. Sieben erhielten sie. Der achte behielt eine alte Version, in der eine Funktion, die jahrelang inaktiv gewesen war, noch aktiv war, und die Funktion begann, Aufträge zu senden, die niemand beabsichtigt hatte. In etwa fünfundvierzig Minuten verlor das Unternehmen 440 Millionen Dollar, und es überlebte nicht als unabhängiges Unternehmen. Die Ursache war kein Fehler im neuen Code. Es war eine Bereitstellung, die eine Grenze hatte, und die Grenze war am falschen Ort.

Drei Fehler, drei Branchen, drei Jahrzehnte, und eine Form. In jedem von ihnen wurde einem System Autorität gegeben, die die Menschen um es herum nicht sehen, nicht überprüfen und nicht rechtzeitig zurücknehmen konnten. Die Verriegelungen der Therac wurden entfernt, weil die Software sie angeblich abdeckte. Die Autorität des MAX war vor den Piloten verborgen, die es fliegen mussten. Knights Testumgebung und Produktionsumgebung waren durch eine Gewohnheit getrennt, nicht durch eine Mauer.

Die Form hat einen Namen in der Sicherheitsliteratur, und der Name ist nicht *Softwarefehler*. Es ist *Autorität ohne Sichtbarkeit*. Ein System kann falsch sein, und ein falsches System, das ein Mensch sehen kann, ist ein Vorfall; ein falsches System, das ein Mensch nicht sehen kann, ist eine Katastrophe, weil die Kompetenz des Menschen, die letzte Verteidigungslinie, nichts hat, womit sie arbeiten kann. Der Therac-Bediener sah einen Code und hatte keine Möglichkeit zu wissen, was er bedeutete. Der MAX-Pilot sah ein Flugzeug, das nach unten pitchte, und hatte keine Möglichkeit zu wissen, warum. Der Knight-Ingenieur ging nach Hause in dem Glauben, dass acht Server den neuen Code hätten.

Der Halt bei Vetreria Bosco ist der mildeste der vier und der lehrreichste, weil nichts verborgen war und niemand starb. Der Agent sagte, was er tat, warum und mit welcher Zuversicht. Das Versagen war, dass die Zuversicht sich auf die Messung bezog und nicht auf das Instrument, und dass das Werk keine Möglichkeit hatte, den Satz eines Mannes — *das Passmaß passt* — an denselben Ort zu bringen wie die Zahl.

## Die fünf Kontrollen

Die Überprüfung fand am achtundzwanzigsten Mai statt, im Besprechungsraum neben dem Verkaufsbüro, mit fünf Personen: Ferrero, Gatti, Bianchi, dem Wartungsleiter und dem Ingenieur, der das Modell gebaut hatte. Sie dauerte zwei Stunden und vierzig Minuten und brachte fünf Änderungen hervor, und sie sind die fünf Kontrollen, die dieses Buch für den Rest seines Lebens verteidigen wird.

![Diagramm](../../assets/diagrams/d22-governance.DE.svg)

Die erste ist der Umschlag, das heißt die Liste dessen, was der Agent allein entscheiden darf. Er änderte sich nicht in seinem Grundsatz, aber er änderte sich in einer Klausel. Ein Los darf nicht länger aufgrund eines einzelnen Instruments zurückgehalten werden. Ein Halt erfordert Bestätigung: eine zweite Messung, von einem anderen Instrument, innerhalb von sechzig Minuten, und wenn das zweite Instrument nicht übereinstimmt, wird der Halt zu einer menschlichen Entscheidung, und die Linie läuft weiter, während diese getroffen wird. Die Klausel kostete nichts zu schreiben und hätte 46.000 Euro gespart, was die Definition einer guten Kontrolle ist.

Die zweite ist die Zwei-Schlüssel-Regel, das heißt die Liste dessen, was eine Person benötigt. Jede Aktion mit Kosten über 5.000 Euro, jede Aktion, die die Linie für mehr als eine Stunde stoppt, und jede Aktion, die ein Kundenversprechen berührt, erfordert nun einen zweiten Schlüssel: einen benannten Menschen, der innerhalb von fünfzehn Minuten benachrichtigt wird und genehmigen, ändern oder ablehnen kann. Die Regel ist kein Veto gegen den Agent. Sie ist eine Anforderung, dass eine Entscheidung mit einem hohen Preis zwei Personen beinhaltet, was das Werk bereits für eine Banküberweisung tat und nie für eine gestoppte Linie.

Die dritte ist das Entscheidungsprotokoll, das heißt, was der Agent erklären können muss. Das Protokoll existierte bereits. Was sich änderte, ist, was es enthalten muss: die Quellen mit Zeitstempeln; die Zuversicht und worauf sich die Zuversicht bezieht; die in Betracht gezogenen Alternativen und warum sie abgelehnt wurden; und jeglichen menschlichen Widerspruch, aufgezeichnet als Widerspruch und nicht als Rauschen. Dieser letzte Punkt ist der, der die Überprüfung am meisten interessierte, weil Gattis Satz um elf Uhr die richtige Antwort gewesen war und keine Spur hinterlassen hatte. Das Werk hat jetzt einen Knopf am Glaskasten, der einen Widerspruch in das Protokoll schreibt, mit einem Namen und einer Zeit, und der Agent muss ihn anerkennen, bevor er erneut zu demselben Thema handelt.

Die vierte ist der Kill-Switch, das heißt, wie man es stoppt. Es gab einen, insofern der Schichtleiter die Befugnis hatte, den Agent zu überschreiben, und er versagte auf die Weise, wie diese Dinge versagen: die Befugnis war real, der Knopf war ein Menüpunkt drei Ebenen tief auf einem Bildschirm, den der Schichtleiter nicht benutzte, und niemand hatte jemals geübt. Es ist jetzt ein physischer Knopf neben dem MES-Terminal, rot, auf Italienisch beschriftet, und er tut eines: Er versetzt den Agent für den Rest der Schicht in den reinen Beratungsmodus, ohne Diskussion und ohne Bestätigung. Das Werk übt ihn zweimal im Jahr, an einem Dienstag, vier Minuten lang, so wie es den Feueralarm übt.

Die fünfte ist die Überprüfung, das heißt, wie das Werk lernt. Einmal im Monat, für eine Stunde, betrachten fünf Personen die zehn Entscheidungen mit der niedrigsten Zuversicht, jeden Halt und jede Überschreibung und stellen eine Frage: War dies richtig? Der Vorsitzende ist nicht der Ingenieur, der den Agent gebaut hat, weil ein Mann sein eigenes Modell nicht prüfen kann, und die Protokolle gehen an den Eigentümer, der sie liest, was der einzige Grund ist, warum sonst jemand sie ernst nimmt.

## Was der Agent zeigen muss

Die Kontrollen sind das Gerüst. Was sie funktionieren lässt, ist eine Eigenschaft, die die Industrie Observability nennt, und die ein Werkleiter „die Arbeitsweise sehen können“ nennen würde.

Drei Dinge müssen für jede Entscheidung sichtbar sein, und der Halt bei Vetreria Bosco scheiterte auf alle drei auf dieselbe Weise.

Die Quellen: welches Instrument, welche Aufzeichnung, welches Dokument, mit Zeitstempel und Kennzeichen. Das Protokoll des Agents sagte *GD-3, letzte 400 Messwerte*, was wahr und unzureichend war, weil es nicht sagte, dass die Kalibrierungskonstante, die an GD-3 angehängt war, eine Aufzeichnung mit einem Datum war, und dass dieses Datum älter war als das Zertifikat im Qualitätsbüro.

Die Zuversicht: 0,91, was wie eine starke Zahl klang und eine Aussage über die Streuung der letzten vierhundert Messwerte war. Es war keine Aussage darüber, ob das Instrument die Wahrheit sagte, und der Agent hatte keinen Wortschatz für diese Unterscheidung, weil niemand ihm einen gegeben hatte. Eine Zuversicht, die nicht sagt, worüber sie zuversichtlich ist, ist eine Zahl, die sich selbst schmeichelt.

Die Alternativen: was sonst hätte getan werden können. Noch einmal mit dem Passmaß messen. Das Labor fragen. Eine Stunde warten. Der Agent erwog keine von ihnen, weil keine davon ein Werkzeug war, das er hatte.

Dieser letzte Punkt ist der Ort, an dem ein Protokoll, das die meisten Werke noch nie gehört haben, zu einem Governance-Instrument wird. Das Model Context Protocol, veröffentlicht im November 2024, ist eine Möglichkeit zu erklären, was ein Agent berühren darf: jede Fähigkeit ist ein Server mit einem Namen, einem Umfang und einer Anmeldeinformation, und der Agent kann nur das aufrufen, was ihm gegeben wurde. Bei Vetreria Bosco ist der Historiendienst schreibgeschützt verfügbar, das Etikettiersystem mit einer Halt-Berechtigung, und die Kalibrierungsaufzeichnungen sind ein dritter Server, auf den der Agent bis Juni nicht Zugriff hatte, weshalb er nicht danach suchte. Die Grenze liegt nicht im Prompt und nicht in einem Politikdokument. Sie liegt in der Liste der Server, die ein Mensch lesen kann, und die in einfacher Sprache sagt, was der Agent tun kann und, durch Auslassung, was er nicht kann.

Das Protokoll macht einen Agent nicht sicher. Es macht die Frage stellbar. Ein Werk, das nicht auflisten kann, welche Werkzeuge sein Agent aufrufen kann, kann die einzige Frage nicht beantworten, die ein Regulierer, ein Prüfer oder ein verängstigter Schichtleiter stellen wird, nämlich: Was kann es uns antun?

Das letzte Instrument ist das Red Team. Einmal im Quartal verbringen zwei Personen, die das System nicht gebaut haben, einen Tag damit, versuchen, es zu etwas Falschem zu bringen: ein falsches Zertifikat, ein veralteter Datensatz, eine plausible E-Mail, ein Sensor, der eine Zahl meldet, die intern konsistent und extern falsch ist. Die Übung bei Vetreria Bosco im September ergab vier Erkenntnisse, drei davon geringfügig, und eine, die wichtig war: Der Agent würde ein Kalibrierungszertifikat von jedem Absender akzeptieren, weil das Zertifikat ein Dokument und das Dokument eine Tatsache war. Er akzeptiert es jetzt nur noch von zwei benannten Adressen und prüft das Zertifikat gegen das Register des Labors.

## Der Einwand

Der Einwand ist nicht, dass der Agent falsch lag. Er ist, dass die Reaktion auf den Fehler darin bestand, sechs Regeln, einen Knopf, ein monatliches Treffen, ein Protokoll und ein Red Team hinzuzufügen, und dass ein System, das all das braucht, ein System ist, das langsamer geworden ist als das, was es ersetzt hat.

Es gibt eine Version dieses Einwands, die richtig ist, und es ist die Version, in der die Kontrollen auf alles angewendet werden. Ein Halt, der zwei Instrumente, einen zweiten Schlüssel, einen Widerspruchskanal und eine Überprüfung erfordert, ist ein Halt, der eine Stunde dauert, und wenn jede Entscheidung in einem Werk eine Stunde dauern würde, würde das Werk stillstehen. Die Antwort ist, dass die Kontrollen nicht einheitlich sind. Sie sind nach dem Preis des Falschliegens gestaffelt, was dasselbe Prinzip ist wie der Umschlag und dasselbe Prinzip wie die Autonomie-Leiter. Eine Anpassung der Pull-Rate um vier Prozent für neun Minuten braucht ein Protokoll und sonst nichts. Ein Halt auf einem Kundenlos braucht ein zweites Instrument und einen Namen. Eine Entscheidung, den Ofen zu stoppen, braucht drei Personen und eine Unterschrift.

Die zweite Version des Einwands ist die ehrliche, und sie kommt von Gatti, im Korridor, nach der Überprüfung. „Soll ich ihm also wieder vertrauen?“

Das soll er nicht, und das Kapitel wäre unehrlich, wenn es das vortäuschte. Vertrauen ist nicht der Mechanismus, und ein Werk, das auf Vertrauen in ein System läuft, hat das Problem nur verlagert. Der Mechanismus ist, dass der Fehler begrenzt, sichtbar und umkehrbar ist: begrenzt durch einen Umschlag, der sagt, was der Agent nicht tun darf, sichtbar in einem Protokoll, das ein Mensch in einer Minute lesen kann, umkehrbar durch einen roten Knopf, der bei einer Übung gedrückt wurde. Das Werk hat nicht entschieden, dem Agent zu vertrauen. Es hat entschieden, dass ein System, das auf eine Weise falsch liegen kann, die sichtbar, protokolliert und innerhalb einer Stunde korrigierbar ist, eine bessere Wette ist als ein System, dessen Fehler sich in Gewohnheiten verteilen und nie niedergeschrieben werden.

Es gibt noch eines zu sagen, und es ist das, was die Überprüfung leise sagte und nicht in die Protokolle aufnahm. In den drei Jahren vor dem Agent hatte das Werk zwei fehlerhafte Lieferungen, verursacht durch dasselbe Messgerät und dasselbe menschliche Urteil: ein Los, das freigegeben worden wäre, hätte zurückgehalten werden müssen, beim Kunden gefunden, gutgeschrieben. Keines davon führte zu einem Treffen, weil keines davon besonders jemandes Schuld war, und ein Versagen, das allen gehört, gehört niemandem. Der Fehler des Agents führte zu einer zweistündigen Überprüfung, fünf Kontrollen und einem Red Team. Das ist kein Grund, falsch zu liegen. Es ist ein Grund, einen Fehler zu bevorzugen, der ein Dokument hinterlässt.

Ferrero behielt den Agent. Sie behielt ihn mit Bedingungen, und sie sagte den Satz, den ich von jedem Werkleiter gehört habe, der diese Entscheidung getroffen hat, und nie von einem, der es nicht getan hat: „Wenn wir ihn ausschalten, gehen wir zurück dazu, durch Zufall recht zu haben.“

Falsch zu liegen hat einen Preis. Langsam zu sein auch, und der Preis des Langsamseins wird jeden Tag gezahlt, in kleinen Beträgen, von Menschen, die nie die Rechnung sehen. Das nächste Kapitel setzt beides auf dieselbe Tabelle und versucht, sie zusammenzuzählen.
