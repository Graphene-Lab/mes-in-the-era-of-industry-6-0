# Kapitel 16 --- Eine Maschine, Drei Monate, Neun Millionen

Es gibt ein Loch in der Montagehalle von Bertolini Impianti. Es ist 6:55 Uhr an einem Montag in der achten Woche, und das Loch ist dort, wo der gegossene Rahmen sein sollte.

Das Loch ist Bucht drei, und es ist kein Loch im Boden. Es ist ein Loch in Form einer Maschine: ein Rechteck aus Kreide auf dem Beton, elf mal drei Meter, zwei Stahlböcke an den Enden, ein Satz Ankerschrauben in Pappschläuchen, und darüber, geparkt und wartend, ein Portalkran mit seinem Haken auf Brusthöhe. Um das Loch herum ist die Halle voll. Bucht eins hat eine halb fertig gebaute Wickelmaschine, deren Edelstahlpaneele in der Reihenfolge, in der sie montiert werden, an einem Bock lehnen. Bucht zwei hat eine Maschine mitten in ihrer elektrischen Phase, einen Mann auf einer Leiter mit einem Kabeltrasse und den Geruch von Schneidöl, der aus dem Bearbeitungsbereich am Ende des Gebäudes kommt. Bucht vier hat eine Maschine, die fast fertig ist, in Stretchfolie von der Taille abwärts eingewickelt wie etwas, das für eine Reise vorbereitet wird.

Sofia Bertolini geht zu dieser Stunde durch die Halle, weil die Halle ihr die Wahrheit auf eine Weise sagt, wie es der Projektbericht nicht tut. Sie ist vierunddreißig und leitet diese Projekte seit sechs Jahren, und sie hat gelernt, dass der Bericht eine Zusammenfassung von Absichten ist, während der Boden eine Zusammenfassung von Tatsachen ist. Bucht drei ist eine Tatsache. Der Rahmen, der dorthin gehört, ist ein Gussstück, fünf Tonnen Grauguss, im Februar bei einer Gießerei in Modena bestellt, für Ende der siebten Woche versprochen, und er ist nicht da.

Eine Verpackungsmaschine wie die in Bucht drei ist kein Produkt im Sinne, wie ein Tumbler ein Produkt ist. Sie ist ein Projekt mit einer Seriennummer. Sie kostet neun Millionen vierhunderttausend Euro, sie braucht neunzig Tage von der Freigabe der Zeichnungen bis zur Werksabnahme, und sie wird für ein Lebensmittelunternehmen in Bayern gebaut, das sie in eine Anlage einbauen will, die derzeit ein Feld mit einer Betonplatte ist. Die Maschine wird achttausend Tabletts pro Stunde füllen, versiegeln und kartonieren. Sie wird die einzige ihrer Art sein, weil das Tablett des Kunden nicht wie andere Tabletts ist und die Linie des Kunden nicht wie andere Linien, und der ganze Grund, warum Bertolini existiert, ist, dass jemand das Ding bauen muss, das noch nicht existiert.

Um 6:55 Uhr ist die Maschine im Zeitplan. Bertolini weiß das, weil sie um 6:40 Uhr nachgesehen hat, und der Zeitplan sagte es, und der Zeitplan war acht Wochen lang richtig, was in diesem Geschäft eine Art Wunder ist. Um 9:20 Uhr klingelt das Telefon und das Wunder endet.

## Ein Auftrag, eine Stückliste

Die Produktionsform heißt Engineer-to-Order, und der Name ist zutreffend in einer Weise, wie es die meisten Namen in der Fertigung nicht sind. Der Kunde bestellt keine Maschine aus einem Katalog. Der Kunde bestellt eine Maschine, die entworfen werden muss, und das Design ist Teil des Auftrags, und der Auftrag ist eine Einheit.

Alles in der Anlage folgt daraus. Es gibt so etwas wie eine Stückliste nicht, weil es keine Standardmaschine gibt. Es gibt eine Stückliste für Auftrag 214, und sie hat 4.300 Positionen, und 900 davon sind einzigartig für diese Maschine, und einige davon wurden letzten Monat erstellt. Die Fertigungsroute ist ebenfalls einzigartig: Die Abfolge der Operationen, die Stahl und zugekaufte Komponenten in Maschine 214 verwandelt, existiert nur einmal, für diesen Auftrag, und wird nie wieder in genau dieser Form verwendet.

Dies ändert, was die Software tun muss. In einer Glasfabrik schützt das MES einen Rhythmus; in einem Werk wie Bertolini gibt es keinen Rhythmus zu schützen, weil es keine Wiederholung gibt. Was es stattdessen gibt, ist eine Kette von Abhängigkeiten, und die Aufgabe des Systems ist zu wissen, welches Glied tragend ist. Der Rahmen ist ein Glied. Das Getriebe ist ein Glied. Die Zustimmung des Kunden zu den elektrischen Zeichnungen ist ein Glied. Der Kran, der den Rahmen in die Bucht hebt, ist ein Glied, und er ist für einen bestimmten Tag gebucht, und wenn der Rahmen nicht da ist, ist der Kran auch nicht da, weil er zu einem anderen Auftrag geht.

Die Disziplin, die dies benennt, ist die kritische Kette, die Eliyahu Goldratt Ende der 1990er Jahre als Anwendung seiner Theorie der Einschränkungen auf das Projektmanagement beschrieb. Die Idee ist einfach und unbequem. Jede Aufgabe in einem Projektplan trägt eine versteckte Sicherheitsmarge, weil die Person, die sie schätzt, weiß, dass Dinge schiefgehen, und die Schätzung aufpolstert. Wenn die Aufgaben verkettet sind, addieren sich die Margen nicht zu Sicherheit; sie addieren sich zu Verzögerung, weil eine Aufgabe, die früh fertig ist, von einer Aufgabe gefolgt wird, die spät beginnt, und die Marge durch den Raum zwischen ihnen verbraucht wird, nicht durch die Arbeit. Die Methode der kritischen Kette zieht die Margen aus den einzelnen Aufgaben heraus und legt sie in einen einzelnen Puffer am Ende der Kette, und verwaltet dann den Puffer als eine Zahl: wie viel davon aufgebraucht wurde, von wem und warum.

Für Maschine 214 verläuft die kritische Kette von der Freigabe der Zeichnungen über die Fertigung, Montage und die Werksabnahme. Der Rahmen ist darauf, und der Rahmen hat keinen Puffer, was eine höfliche Art zu sagen ist, dass jeder Tag, an dem der Rahmen zu spät kommt, ein Tag ist, an dem die Maschine zu spät kommt.

![Diagramm](../../assets/diagrams/d16-project-phases.DE.svg)

Das andere, das hier anders ist, ist das Dokument. In einem Werk, das tausend identische Teile herstellt, ist die Zeichnung eine Referenz. In einem Werk, das eine Maschine herstellt, ist die Zeichnung das Produkt, und die Maschine ist die Zeichnung, die physisch geworden ist. Die Dokumentation ist also nicht Papierkram um die Arbeit herum; sie ist die Arbeit. Es gibt 1.900 Zeichnungen für Maschine 214, und jede davon hat eine Revision, und die Revision auf der Werkstatt muss die Revision im Büro sein, sonst bohrt ein Mann ein Loch, wo das vorherige Design einen Vorsprung hatte.

Das ist, was eine technische Änderung ist: eine Entscheidung, die Zeichnung zu ändern, getroffen, nachdem die Arbeit begonnen hat. Sie kommt als ECN, eine technische Änderungsmitteilung, mit einer Nummer, einem Grund und einer Gültigkeit, und die Gültigkeit ist der schwierige Teil. Eine Änderung, die in Woche zwei einfach ist, ist in Woche neun teuer, weil bis Woche neun das Material geschnitten ist. Die Aufgabe des Systems ist es, für jede Änderung zu wissen, welche physischen Teile sie berührt und welche nicht, und die Antwort auf dem Boden wahr zu machen, bevor sie auf dem Bildschirm wahr ist.

Und das Letzte ist die Seriennummer. Maschine 214 ist eine Einheit mit einer Geschichte, und die Geschichte ist das Ist-Datensatz: jede Baugruppe, jeder Test, jede Abweichung, jede Nacharbeit, jedes Zertifikat, gebunden an die Nummer und für zwanzig Jahre aufbewahrt, weil der Kunde zwanzig Jahre lang Tabletts verkaufen wird und jedes Mal anrufen wird, wenn etwas quietscht.

## Die Gießerei in Modena

Das Telefon klingelt um 9:20 Uhr, und es ist Bassi, der die Gießerei in Modena besitzt, und der einundsechzig ist und seit neunzehn Jahren für Bertolini gießt.

„Sofia. Der Rahmen ist in der Form gerissen.“

„Sagen Sie das noch einmal.“

„Er ist während des Abkühlens gerissen. Ein heißer Riss, am dritten Bein. Es ist kein kleiner Riss, es ist ein Bein. Wir müssen neu modellieren und neu gießen. Drei Wochen.“

„Bassi, die Maschine steht in der Halle. Die Bucht ist leer. Der Kran ist für Donnerstag gebucht.“

„Ich weiß. Es tut mir leid. Drei Wochen.“

Sie legt den Hörer auf und steht im Flur mit der Hand noch darauf. Drei Wochen bei einem neunzig Tage dauernden Projekt sind ein Drittel des Projekts. Sie macht die Rechnung, die jeder Projektleiter in den ersten zehn Sekunden macht, die Rechnung der Strafklausel: 2 Prozent des Vertragswerts pro Woche Verspätung, gedeckelt auf 10 Prozent. Zwei Prozent von 9,4 Millionen Euro sind 188.000 Euro pro Woche, und drei Wochen sind 564.000 Euro, und das, bevor irgendjemand die stillstehende Linie des Kunden auf einem Feld in Bayern mitzählt.

Klaus Wagner ist in der Halle, als sie zurückkommt. Wagner ist der ansässige Ingenieur des Kunden, aus Bayern für die Dauer des Baues entsandt, und er hat ein Büro von der Größe eines Abstellraums neben der Montagehalle und die Angewohnheit, genau im falschen Moment aufzutauchen, was sein Job ist.

„Der Rahmen?“, sagt er.

„Heißer Riss. Drei Wochen.“

Wagner sieht eine Weile auf Bucht drei. Er ist kein theatralischer Mann, und er sagt nichts über Strafen, weil er es nicht muss.

„Dann sind wir zu spät“, sagt er.

„Dann sind wir zu spät“, sagt Bertolini, „es sei denn, wir sind es nicht.“

Um 9:24 Uhr, während die beiden noch immer am Kreiderechteck stehen, ruft der Agent Wagners Mobiltelefon an. Er ruft den Ingenieur des Kunden an und nicht den Leiter des Werks, weil die erste Entscheidung, die getroffen werden muss, die des Kunden ist. In den vier Minuten seit Bassis Anruf hat er fünf Dinge getan: Er hat die Verzögerung schriftlich bei der Gießerei bestätigt, er hat die Montagesequenz um den fehlenden Rahmen herum neu aufgebaut, er hat berechnet, was die neue Sequenz für die Werksabnahme bedeutet, er hat eine zweite Quelle für Gussstücke eröffnet, und er hat die Änderung ausgearbeitet, die die Verzögerung ermöglicht.

Die Neusequenzierung ist der Teil, der wichtig ist und der Teil, der schwer zu erklären ist für jemanden, der keine Maschine gebaut hat. Die Montage von 214 war als Sequenz geplant: Rahmen zuerst, dann der Antriebsstrang, dann die Schaltschränke, dann die Hydraulik, dann die Schutzvorrichtungen, dann der Test. Mit dem fehlenden Rahmen kann der erste Schritt nicht beginnen, und ein Plan, der die Sequenz respektiert, stoppt. Aber die Sequenz ist nicht die einzige Reihenfolge, in der die Arbeit erledigt werden kann. Die Schaltschränke können auf der Bank gebaut und verdrahtet werden, weil sie am Ende am Rahmen verschraubt werden. Die Hydraulikpumpeneinheit kann eigenständig auf ihrem eigenen Gestell montiert und getestet werden. Die Schutzpaneele können zugeschnitten und lackiert werden. Was nicht getan werden kann, ist die Ausrichtung des Antriebsstrangs, die den Rahmen benötigt, der da ist und waagerecht ist.

Also stoppt der Agent das Projekt nicht. Er verlagert 340 Arbeitsstunden von der kritischen Kette auf die Bank, wo sie parallel zur Gießerei laufen können, und lässt die Ausrichtung und die Endmontage dort, wo sie sind, am Ende, wartend auf den Rahmen. Die Auswirkung auf das Testdatum sind nicht drei Wochen. Es sind neun Tage, weil neun Tage die Menge an Arbeit sind, die wirklich nicht verlagert werden kann.

Um 9:41 Uhr eröffnet er eine zweite Quelle. Es gibt eine Gießerei in Brescia, Corradi, die bereits für Bertolini gegossen hat und im Juli Kapazität hat, und der Agent schickt ihr die Zeichnungen für die nächsten drei Rahmen dieser Familie, nicht den aus Modena, und bittet um ein Angebot und einen Termin. Das Angebot kommt mit 7.000 Euro mehr pro Rahmen zurück. Das ist der Preis dafür, keinen einzelnen Ausfallpunkt zu haben, und es ist ein Preis, der an dem Tag anders aussieht, an dem der einzelne Ausfallpunkt versagt.

Um 10:05 Uhr eröffnet er ECN-311. Das Lagergehäuse am Antriebsende war Gegenstand einer langen Auseinandersetzung zwischen der Ingenieurabteilung von Bertolini und der des Kunden, weil das ursprüngliche Design einen Vibrationsmodus am oberen Ende des Drehzahlbereichs aufweist, und die Behebung ist ein schwereres Gehäuse, das eine Nachbearbeitung des Rahmens erfordert hätte. Der Rahmen wird ohnehin neu gegossen. Die Änderung kann zu den Kosten einer Zeichnungsrevision und eines neuen Modells vorgenommen werden, anstatt zu den Kosten einer Nacharbeit.

Wagner nimmt den Anruf in der Halle entgegen, und er stellt drei Fragen, und die dritte ist die, die zählt.

„Wenn wir neun Tage akzeptieren, was sage ich meinem Vorstand?“

„Sagen Sie ihnen, der Test ist am einundzwanzigsten Juni und die Lieferung am sechsundzwanzigsten, was das Vertragsdatum ist, weil wir den Puffer in der Versand- und Installationsphase nutzen werden. Und sagen Sie ihnen, das Lagergehäuse ist überarbeitet, und der Vibrationsmodus ist weg, ohne zusätzliche Kosten.“

Es gibt eine Pause in der Leitung, und Bertolini, die Wagners Gesicht beobachtet, sieht den Moment, in dem die Rechnung ankommt. Neun Tage beim Test, null Tage bei der Lieferung, und ein kostenlos behobener Fehler ist eine bessere Geschichte als drei Wochen Verspätung und ein Vibrationsproblem, das in Bayern entdeckt wird.

„Schicken Sie mir den überarbeiteten Meilenstein schriftlich“, sagt Wagner. „Heute.“

## Was der Gantt gesagt hätte

Ein traditionelles MES hätte getan, was Projektsysteme tun, nämlich die Balken rot einfärben.

Um 9:20 Uhr wäre die Aufgabe des Rahmens verschoben worden, das Fertigungsdatum wäre nach hinten gerutscht, und jede abhängige Aufgabe wäre mitgerutscht, und das Gantt-Diagramm hätte eine Kaskade von roten Balken gezeigt, die in einer Werksabnahme drei Wochen später als geplant enden. Das ist nicht nichts. Eine Kaskade von roten Balken ist eine wahre Aussage über den Plan, und es ist die Aussage, die ein Projektleiter braucht, um mit der Arbeit zu beginnen.

Aber das Diagramm wäre ein Bild der Konsequenz gewesen, kein Vorschlag zur Ursache. Es hätte nicht gewusst, dass 340 Stunden der Montage auf die Bank verlegt werden könnten, weil dieses Wissen in der Fertigungsroute und in den Köpfen der Monteure lebt, und die Route im System sagte *Rahmen zuerst*. Es hätte die Gießerei in Brescia nicht angerufen, weil die Gießerei ein Lieferanten-Datensatz ist, keine Entscheidung. Es hätte die ECN nicht eröffnet, weil die ECN ein Gespräch zwischen zwei Ingenieurabteilungen ist. Und es hätte Wagner nicht angerufen, weil der Ingenieur des Kunden eine Person ist, und das System hatte kein Telefon.

Also wäre die Projektleiterin aus der Halle zurückgekommen, hätte auf die roten Balken geschaut und mit dem Telefonieren begonnen. Sie hätte zwei Tage am Telefon verbracht: mit der Gießerei, um zu sehen, ob aus drei Wochen zwei werden könnten; mit dem Kunden, um eine Verlängerung zu bitten; mit ihrem eigenen Produktionsleiter, um zu sehen, ob die Bucht in der Zwischenzeit für etwas anderes genutzt werden könnte. Zwei Tage sind keine Übertreibung; es ist das, was die Rechnung eines solchen Projekts hervorbringt, weil jeder Anruf vorbereitet werden muss, und jede Antwort den Plan ändert, und der Plan muss neu gezeichnet werden, bevor der nächste Anruf erfolgt.

Am Ende der zwei Tage hätte sie das meiste von dem bekommen, was der Agent in fünfundvierzig Minuten bekommen hat, und sie hätte es später bekommen, und die Verzögerung wäre drei Wochen statt neun Tage gewesen, und die Strafe wäre 564.000 Euro gewesen, und das Lagergehäuse wäre immer noch das alte.

Hier ist das Protokoll.

```
09:22:14  frame FC-214-01: hot tear at casting; foundry quotes 21 days
09:22:40  critical chain: frame float 0; FAT W11 exposed; penalty 564k
09:23:05  action: 340 h of assembly moved to bench; bay 3 sequence rebuilt
09:23:31  action: FAT 12 June to 21 June; delivery 26 June held on shipping float
09:24:02  call: Wagner, 6 min 20 s; revised milestone proposed, written to follow
09:41:10  second source: Corradi, Brescia; frames 2 to 4 at +7k each
10:05:22  ECN-311 opened: bearing housing rev C; pattern change, no rework
```

Sieben Zeilen, und die ersten beiden sind die Situation und die letzten fünf die Antwort. Eine Person, die sie am Ende des Tages liest, kann die gesamte Entscheidung rekonstruieren, was der Test ist, den ich an jedes Protokoll anlegen würde.

Der Einwand hier ist ein anderer als die in den vorherigen Kapiteln, und er kommt von der Ingenieurabteilung. Ein System, das in der ersten Stunde die Montage neu sequenziert, eine zweite Gießerei qualifiziert und eine technische Änderung eröffnet, ist ein System, das drei Entscheidungen trifft, die drei verschiedenen Personen gehören. Der Produktionsleiter besitzt die Sequenz. Der Einkaufsleiter besitzt die zweite Quelle. Der Chefingenieur besitzt die ECN. Was gibt einem Agent das Recht, alle drei zu berühren?

Nichts, es sei denn, der Rahmen sagt es so, und der Rahmen bei Bertolini ist auf eine Weise geschrieben, die es wert ist beschrieben zu werden, weil er der konservativste in diesem Buch ist. Der Agent darf die Arbeit in der Halle neu sequenzieren, solange er kein Testdatum oder ein Kundenversprechen ändert; das ist die delegierte Befugnis des Produktionsleiters, stündlich ausgeübt. Er darf ein Angebot bei einem zugelassenen Lieferanten anfordern, aber keine Bestellung über 25.000 Euro aufgeben; die Corradi-Rahmen gingen um 11:00 Uhr an den Einkaufsleiter mit einer Empfehlung. Und er darf eine ECN eröffnen, aber keine genehmigen; ECN-311 ging um 10:40 Uhr an den Chefingenieur, und er unterzeichnete sie um 14:20 Uhr nach Änderung einer Toleranz.

Was der Agent in der ersten Stunde tat, war nicht, drei Dinge zu entscheiden. Er bereitete drei Entscheidungen vor, in der Form, in der jeder Eigentümer sie treffen konnte, und er erledigte den Teil, der reine Arbeit ist: die Rechnung der neuen Sequenz, die Zeichnungen für das Angebot, den Entwurf der Änderung. Die Entscheidungen werden von Menschen getroffen, am selben Tag, zu den Zeiten, zu denen sie sie ohnehin getroffen hätten. Der Unterschied ist, dass sie am Montag statt am Mittwoch getroffen werden.

## Die Rechnung von drei Wochen

Die Strafklausel ist die einfachste Rechnung in diesem Buch, und es lohnt sich, sie langsam zu machen, weil sie erklärt, warum Projektleiter altern.

Der Vertrag beträgt 9,4 Millionen Euro. Die Klausel besagt 2 Prozent des Vertragswerts für jede Woche Verspätung, gedeckelt auf 10 Prozent. Zwei Prozent von 9,4 Millionen Euro sind 188.000 Euro, und drei Wochen sind 564.000 Euro. Die Obergrenze ist 940.000 Euro, also liegt eine dreiwöchige Verspätung innerhalb der Obergrenze und es gibt keine Erleichterung darin: Der Kunde nimmt das Geld und der Lieferant nimmt den Verlust.

Dagegen kostet die Neusequenzierung 38.000 Euro an Überstunden, weil die Bankarbeit abends erledigt werden muss, um die Monteure für den Rahmen frei zu halten, wenn er ankommt, und 11.000 Euro für Expressfracht, weil zwei zugekaufte Komponenten geflogen statt verschifft werden müssen. Das sind 49.000 Euro, und es kauft neun Tage beim Testdatum und alle drei Wochen beim Lieferdatum zurück.

Die zweite Gießerei kostet 7.000 Euro mehr pro Rahmen, und es gibt vier Rahmen in der Maschinenfamilie, also 28.000 Euro pro Maschine, und es entfernt den Zustand, der die Krise verursacht hat. Ob das billig oder teuer ist, hängt davon ab, wie oft eine Gießerei einen fünf Tonnen schweren Guss zerreißt, und die Antwort bei Bertolini war einmal in neunzehn Jahren, was wie nie klingt, bis man das Projekt ist, bei dem das einmal passiert ist.

Und dann gibt es die Zahl, die nie im Vertrag auftaucht: die Linie des Kunden. Die Maschine füllt achttausend Tabletts pro Stunde, und das Werk in Bayern ist ein Feld mit einer Betonplatte darauf, und jede Woche, in der die Maschine zu spät kommt, ist eine Woche, in der der eigene Start des Kunden verschoben wird, und ein Start, der sich verschiebt, kostet Geld, das keine Strafklausel jemals wieder hereinholen wird. Deshalb schreit Wagner nicht über die 564.000 Euro. Er schützt nicht die Strafe. Er schützt ein Datum, das er bereits jemand anderem versprochen hat.

## Vier Millionen Ziegelsteine

Die Kuppel von Santa Maria del Fiore in Florenz ist die größte je gebaute Mauerwerkskuppel, und sie wurde ohne das gebaut, was jeder für notwendig hielt, was eine Kuppel braucht.

Filippo Brunelleschi begann sie 1420 und beendete sie 1436, und sie ist fünfundvierzig Meter breit an der Basis und steigt zu einer Höhe auf, die kein Gerüst, kein hölzernes Gerüst, vom Boden der Kathedrale aus hätte erreichen können. Die konventionelle Art, einen Bogen oder eine Kuppel zu bauen, ist, einen hölzernen Rahmen darunter zu bauen, den Stein auf den Rahmen zu legen und den Rahmen wegzunehmen, wenn der Mörtel getrocknet ist. Für die Kuppel von Florenz hätte dieser Rahmen einen Wald und ein Vermögen erfordert, und Brunelleschi baute ihn nicht. Er baute die Kuppel in Lagen aus Stein, die in einem Heringgrätenmuster verlegt wurden, wobei jede Lage die darüber liegende stützte und von der darunter liegenden gestützt wurde, und er baute zwei Schalen, eine innere und eine äußere, die durch Rippen miteinander verbunden waren, so dass das Ganze eine Kette von Abhängigkeiten war, in der jedes Element von den Elementen um es herum gehalten wurde.

Vier Millionen Ziegelsteine, mehr oder weniger, und keiner von ihnen konnte in der falschen Reihenfolge verlegt werden. Die Kuppel ist ein Projekt, kein Produkt: Sie hat eine kritische Kette, und die Kette verläuft durch die Lagen, und wenn eine Lage zu spät kommt, wartet das Ganze, weil die nächste Lage nichts hat, worauf sie stehen kann.

Die Männer, die sie bauten, verstanden etwas, das das Gantt-Diagramm fünf Jahrhunderte später wiederentdeckte: In einem Projekt ist die Sequenz das Produkt. Man kann das Verlegen einer Lage nicht parallelisieren, aber man kann fast alles andere parallelisieren, und die Kunst ist zu wissen, was was ist. Brunelleschi verbrachte Jahre, bevor der erste Ziegelstein verlegt wurde, mit Modellen, Zeichnungen und Auseinandersetzungen mit den Vorstehern der Kathedrale, und die Auseinandersetzungen drehten sich um die Sequenz, weil die Sequenz das Einzige war, was fehlschlagen konnte.

Maschine 214 ist eine Kuppel mit einer Seriennummer. Der Rahmen ist die Lage, die da sein muss, bevor die nächste verlegt werden kann, und die Schaltschränke sind die Steine, die im Hof zugeschnitten und bearbeitet werden können, während die Lage wartet. Der Unterschied ist, dass Brunelleschi kein Telefon hatte, und keine Gießerei in Brescia, und keine Möglichkeit, um neun Uhr morgens zu erfahren, dass der Guss gerissen war, und keine Möglichkeit, 340 Arbeitsstunden in derselben Stunde auf eine Bank zu verlagern. Er hatte ein Modell und eine Kette von Abhängigkeiten und ein Leben, und er nutzte sie gut genug, um fertigzustellen.

Bertolini hat auch ein Modell, und es ist in der Cloud, und es kennt die Route, den Puffer, die Strafklausel und die Telefonnummer des Ingenieurs des Kunden. Das ist nicht dasselbe wie Brunelleschi zu sein. Es ist dasselbe wie einen sehr guten Schreiber zu haben, der niemals schläft, und in einem Projektgeschäft ist der Schreiber, wo das Geld ist.

Der Test an 214 findet am 21. Juni statt, und die Maschine versendet am 26. Juni, und der Start des Kunden verschiebt sich nicht. In der Halle ist Bucht drei weitere drei Wochen leer und dann nicht mehr, und der Kran kommt an einem Donnerstag zurück, und der Rahmen geht hinein, und die Monteure erledigen in neun Tagen, was der Plan ihnen drei Wochen gegeben hatte, weil die Bankarbeit bereits erledigt ist.

Manche Werkstätten bauen eine Maschine im Jahr. Andere bauen alles einmal, in Losgröße eins, auf Maschinen, die bereits gebucht sind, für Kunden, die es am Freitag brauchen.

Officine Valli in Brescia hat vierzehn Aufträge in der Warteschlange und fünf Maschinen, und um 10:20 Uhr an einem Dienstagmorgen verliert eine von ihnen ihre Spindel.
