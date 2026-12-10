# Kapitel 9 --- Die Form der Daten

In der Abfüllhalle von Acque Alpina, in Trentino, gibt es am Ende der Linie einen Bildschirm, den Irene Dallago die Zahlenwand nennt. Es ist ein großer Monitor, der auf Augenhöhe neben dem Palettierer montiert ist, und er zeigt etwa vierzig Werte in einem Raster an, jeder mit einem Tag-Namen, einem aktuellen Wert und einem kleinen farbigen Quadrat, das grün ist, es sei denn, etwas ist nicht in Ordnung. Vierundzwanzigtausend Flaschen pro Stunde passieren daran vorbei. Die Linie ist laut, das Licht ist weiß, und der Bildschirm ist das Einzige in der Halle, das sich nicht bewegt.

Ich verbrachte einen Nachmittag davor mit einem Ausdruck der Tag-Liste des Historikers, die vierhundert Seiten lang ist, und ich spielte ein Spiel, das ich jedem empfehle, der verstehen möchte, warum Integrationsprojekte scheitern. Ich zeigte auf einen Tag und fragte, was er misst. Meistens wusste Irene es. Manchmal wusste sie es nicht, und sie rief den Wartungstechniker, und er wusste es. Zweimal mussten wir jemanden anrufen, der in Ruhestand gegangen war.

Der Tag, der das Spiel beendete, hieß `AI_1047`. Er befand sich inmitten einer Gruppe analoger Eingänge auf der Karbonisierungslinie, und sein Wert war null. Er war seit langer Zeit null. Irene dachte, es sei ein Druckgeber. Das Wartungsprotokoll, eine Tabelle, die vom Techniker geführt und zuletzt 2019 abgeglichen wurde, besagte, dass der Geber auf dieser Schleife 2018 ausgetauscht worden war und der neue an einen anderen Eingang angeschlossen wurde, und dass der alte Kanal im Programm belassen wurde, weil dessen Entfernung einen Download erforderte, und ein Download eine Abschaltung erforderte, und die Abschaltung aus diesem Grund nie geplant worden war.

So schrieb `AI_1047` seit 2018 jede Sekunde eine Null. Der Historiker hatte jede einzelne davon aufbewahrt. Acht Jahre, mit einer Probe pro Sekunde, sind etwa zweihundertfünfzig Millionen Nullen, und sie wurden mit derselben Sorgfalt gespeichert wie die Temperatur des Pasteurizers, im selben Archiv komprimiert, auf derselben Festplatte gesichert und jeden Freitag auf eine Festplatte kopiert, die jemand mit nach Hause nimmt.

Ich stellte die offensichtliche Frage. „Warum bewahrt der Historiker es auf?“

„Weil niemand ihm gesagt hat, es nicht zu tun“, sagte Irene.

Das ist der Zustand von Industriedaten in einem Satz. Die Fabrik leidet nicht unter Datenmangel. Sie leidet unter Bedeutungsmangel, und das sind nicht dieselben Engpässe.

## Acht Jahre Nullen

Die Nullen sind etwa eine Minute lang lustig, und dann sind sie es nicht mehr, weil sie ein Symptom eines strukturellen Problems sind, das mehr kostet als jedes einzelne Projekt in diesem Buch.

Ein Historiker ist eine Maschine zum Aufbewahren von Zahlen. Er ist sehr gut darin. Er weiß nicht, was eine Zahl ist. Er weiß, dass ein Tag existiert, dass er einen Namen hat, dass er einen Datentyp hat, dass er einen Zeitstempel hat und dass ein Wert eingetroffen ist. Er wird den Wert aufbewahren, ob der Geber nun lebt, tot ist, getrennt ist oder einen Fehlercode als Zahl meldet. Er wird ihn aufbewahren, ob der Tag im SPS umbenannt wurde, in welchem Fall er den alten Namen und die neuen Werte aufbewahrt, oder ob dasselbe physische Signal auf zwei Tags abgebildet wurde, in welchem Fall er beide aufbewahrt und sie sich um einen Kalibrierungsversatz unterscheiden, an den sich niemand erinnert.

Ich habe ein Werk gesehen, in dem derselbe Durchflussmesser auf drei Tags abgebildet war, und die drei wurden von drei verschiedenen Berichten verwendet, und die Berichte hatten sich vier Jahre lang widersprochen. Der Widerspruch war bemerkt, diskutiert und durch eine Faustregel gelöst worden: Nimm den aus dem Produktionsbericht, weil es der ist, den der Kunde sieht. Diese Regel ist eine Entscheidung, und sie wurde von niemandem getroffen, und sie lebt im Kopf eines Planers, der nächstes Jahr in den Ruhestand geht.

Die Kosten hierfür sind nicht der Speicher. Speicher ist billig, und zweihundertfünfzig Millionen Nullen kosten weniger als die Kaffeemaschine. Die Kosten liegen in jeder Analyse, die einer Person sagen muss, welche der vierzigtausend Zahlen vertrauenswürdig sind. Dieses Gespräch findet in jedem Werk jede Woche statt, und es ist der Grund, warum ein Datenwissenschaftler, der zu einem Hersteller stößt, etwa ein Jahr bleibt. Die Daten sind da. Sie bedeuten nur nichts, und die Person, die weiß, was sie bedeuten, ist die Person, die gleich in den Ruhestand geht.

## Das Pfund und das Newton

Am Morgen des 23. September 1999 erreichte ein Raumschiff namens Mars Climate Orbiter nach neun Monaten Flug den Mars und passierte die Atmosphäre nicht wie geplant. Es flog hinein. Die Mission war verloren, und die Kosten betrugen einhundertfünfundzwanzig Millionen Dollar.

Die Ursache, als sie gefunden wurde, war eine Einheit. Die Triebwerksdaten, die ein Auftragnehmer dem Navigationsteam lieferte, waren in Pfundkraftsekunden. Die Navigationssoftware, die sie verarbeitete, erwartete Newtonsekunden. Die beiden Zahlen unterscheiden sich um einen Faktor von etwa viereinhalb, und der Fehler, angewendet auf jede kleine Triebwerkszündung über neun Monate der Küstenfahrt, akkumulierte sich zu einer Bahn, die weit genug daneben lag, um das Raumschiff zu zerstören. Es war kein Versagen der Physik, oder der Ingenieurwissenschaft, oder der Kompetenz von jemandem in seinem eigenen Bereich. Es war ein Versagen an der Grenze zwischen zwei Bereichen, die jeweils ihre Arbeit richtig gemacht hatten und sich nicht darauf geeinigt hatten, was eine Zahl bedeutet.

Ich habe über diese Mission mehr nachgedacht als über jedes andere Ereignis in der Geschichte der Software, weil die industrielle Version davon jeden Tag passiert, still, in einer Tabelle, die niemand besitzt.

Die Glashütte kauft Scherben nach Tonne und der Ofen wird nach Kilogramm beladen, und die Umrechnung ist 1.000, und sie ist korrekt, und sie steht an drei Stellen. Die Abfülllinie misst Sirup in Litern pro Stunde und das Rezept ist in Gramm pro Liter, und die Dichte ist eine Funktion der Temperatur, und die Funktion ist in einem Ordner. Ein Lieferant eines Maschinenbauers bietet ein Gussgewicht in Kilogramm an und das Design ist in Millimetern und die Dichte von Grauguss beträgt 7,2 Gramm pro Kubikzentimeter, und die Person, die das weiß, ist die, die am längsten dort ist. Keines davon ist eine Katastrophe. Jedes davon ist ein Ort, an dem eine Zahl um einen Faktor falsch sein kann, und der Faktor ist unsichtbar, weil die Zahl wie eine Zahl aussieht.

Der Mars-Orbiter ist die Version davon, die in die Zeitungen kam. Die Fabrikversion ist eine Charge von 2.400 Kilogramm, die mit 2.400 Pfund beladen wurde, was eine Charge von 1.089 Kilogramm ist, und der Reaktor lief nicht über, und der Ertrag war niedrig, und die Untersuchung dauerte drei Wochen und endete mit einer Notiz in einem Verfahren. Das sind die gewöhnlichen Kosten einer fehlenden Einheit: kein Raumschiff, nur ein schlechter Monat.

## Vier Protokolle und ein Namensraum

Die Fabrik löst das Transportproblem seit fünfundvierzig Jahren, und sie hat es gut gelöst. Das Problem, das sie nicht gelöst hat, ist das Bedeutungsproblem, und der Unterschied zwischen beiden ist der Unterschied zwischen einem Postdienst und einem Adressbuch.

Modbus erschien 1979 von Modicon, und es ist der Grund, warum eine Maschine von 1985 noch immer von einem System von 2026 ausgelesen werden kann. Es ist ein Protocol von erstaunlicher Sparsamkeit: eine Registernummer, ein Funktionscode, ein Wert, eine Prüfsumme. Es hat kein Konzept eines Tag-Namens, einer Einheit oder eines Zeitstempels. Es hat eine Nummer und eine Adresse, und alles andere ist eine Konvention, auf die sich zwei Ingenieure einmal in einem Raum geeinigt und in einem Dokument niedergeschrieben haben, das jetzt in einer Schublade liegt.

OPC erschien 1996 und setzte einen Namen auf das Register. Es basierte auf den Windows-Technologien der Zeit, und es tat für die 1990er Jahre, was Modbus für die 1980er Jahre getan hatte: Es machte die Daten für Software erreichbar, die nicht die eigene Software der Maschine war. Dann, 2006, kam OPC UA, später standardisiert als IEC 62541, und es tat drei Dinge auf einmal. Es verlagerte das Protokoll weg von Windows. Es fügte Sicherheit hinzu, sodass ein Client sich authentifizieren und eine Nachricht verschlüsselt werden konnte. Und es fügte ein Informationsmodell hinzu, was der Teil ist, der hier wichtig ist: OPC UA transportiert nicht nur einen Wert, es transportiert den Typ des Dings, zu dem der Wert gehört, und der Typ kann eine Struktur haben, und die Struktur kann sagen, dass dies eine Temperatur in Grad Celsius ist, die zu einer Zone eines Ofens gehört.

MQTT kam 1999, aus einem Problem in Ölpipelines, und es ist ein Publish-and-Subscribe-Protokoll: Ein Gerät veröffentlicht zu einem Thema, und jeder, der dieses Thema abonniert hat, erhält es. Es ist leicht, es überlebt schlechte Netzwerke, und es ist der Grund, warum ein Sensor mit Batterie ein Jahr lang berichten kann. Darüber hinaus veröffentlichte die Eclipse Foundation eine Spezifikation namens Sparkplug, die ein Zustandsmodell und eine Themenstruktur hinzufügt, sodass ein Abonnent nicht nur wissen kann, dass ein Wert eingetroffen ist, sondern auch, ob das Gerät, das ihn gesendet hat, online ist, und welche Art von Gerät es ist.

Vier Protokolle, vier Epochen, und ein Werk wird alle vier gleichzeitig laufen haben, weil Maschinen dreißig Jahre halten und Protokolle nicht. Das ist kein Problem, das gelöst werden muss; es ist ein Zustand, der verwaltet werden muss. Das Management-Tool ist eine Namenskonvention, und die Industrie hat sich auf einen Namen dafür geeinigt: der unified namespace.

Die Idee ist einfach genug, um in einem Satz ausgesprochen zu werden, und schwer genug, um sie zu tun, dass die meisten Werke sie nie beenden. Jedes Asset bekommt einen Pfad. Jedes Signal bekommt einen Namen innerhalb dieses Pfads. Der Pfad wird aus der eigenen Hierarchie des Werks aufgebaut --- Standort, Bereich, Linie, Maschine, Komponente --- und er ist derselbe Pfad in der SPS, im Gateway, im Historiker und im Agenten. Es gibt einen Namen für die Temperatur am Pasteurizer-Auslass, und er ist derselbe Name im Dashboard, in der Chargenaufzeichnung und in der Abfrage, die der Agent um drei Uhr morgens schreibt.

Der Grund, warum dies schwer ist, ist nicht technisch. Es ist, dass die Namenskonvention das Werk zwingt, zu entscheiden, was seine Assets sind. Ist der Pasteurizer ein Asset oder vier? Ist der zweite Füllkopf eine Komponente der Abfüllmaschine oder ein Asset an sich? Die Antwort hängt davon ab, was Sie fragen wollen, und was Sie fragen wollen, hängt davon ab, was Sie entscheiden wollen, was uns zurück zum Entscheidungsinventar und den neun Entscheidungen bringt, die das Geld tragen.

![Diagramm](../../assets/diagrams/d09-data-path.DE.svg)

## Drei Ebenen der Bedeutung

So hat die Form der Daten drei Ebenen, und ein Werk, das nur die erste hat, ist ein Werk mit einem Historiker und ohne Gedächtnis.

Die erste Ebene ist das Signal: eine Zahl, zu einer Zeit, von einem Kanal. Das ist es, was Modbus Ihnen gibt, und es ist das, was der Historiker speichert, und es ist notwendig und unzureichend.

Die zweite Ebene ist der Tag: ein Name, eine Einheit, ein Typ, ein Bereich. Das ist es, was OPC UA Ihnen gibt, und es ist das, was der unified namespace organisiert. Ein Tag ist ein Versprechen, dass die Zahl etwas Spezifisches bedeutet: dies ist eine Temperatur, in Grad Celsius, am Auslass des Pasteurizers, und sie wird erwartet zwischen 72 und 78 zu liegen, und wenn sie 400 ist, ist der Geber kaputt und nicht die Milch.

Die dritte Ebene ist die Beziehung: dieses Tag gehört zu diesem Asset, dieses Asset führte diesen Auftrag aus, dieser Auftrag gehört zu diesem Kunden, diese Charge verbrauchte diese Losnummer Scherben von diesem Lieferanten. Dies ist die Ebene, die eine Hierarchie nicht halten kann, weil eine Hierarchie ein Baum ist und die Welt ein Graph ist. Der Pasteurizer gehört zur Linie, und die Linie gehört zum Standort, und das ist ein Baum. Aber die Charge, die am Dienstag auf der Linie lief, verbrauchte Material aus drei Losen, von denen eines auch am Montag auf einer anderen Linie verwendet wurde, und das ist ein Graph, und keine Menge an Einrückung wird daraus einen Baum machen.

Das ist es, was Menschen meinen, wenn sie Knowledge Graph sagen, und der Ausdruck wurde von Anbietern ruiniert, die ihn verwenden, um eine Datenbank mit einem anderen Logo zu meinen. Die nützliche Definition ist bescheiden: eine Menge von Objekten und eine Menge von benannten Beziehungen zwischen ihnen, in beide Richtungen abfragbar. Welche Chargen verwendeten Scherben von diesem Lieferanten? Welche Maschinen berührten dieses Los? Welche Kunden erhielten Produkte, die in der Nachtschicht vom 14. März hergestellt wurden? Eine Hierarchie beantwortet die erste Frage nur, wenn Sie bereits wissen, wo Sie suchen müssen. Ein Graph beantwortet sie, weil die Beziehung ein Ding ist, das existiert, mit einem Namen, und von beiden Enden durchlaufen werden kann.

Der Agent braucht alle drei Ebenen, und er braucht sie aus einem Grund, der leicht zu übersehen ist. Er braucht sie nicht, um ein Diagramm zu zeichnen. Er braucht sie, um eine Schlussfolgerung zu ziehen, die ein Mensch ohne Nachdenken macht. Wenn der Ofen driftet und das Scherbenverhältnis hoch ist, denkt eine Person im Werk: Die Scherben kamen aus der Charge, die am Montag zerkleinert wurde, und die Montag-Scherben hatten mehr Grün darin, und grüne Scherben ändern das Schmelzverhalten. Diese Kette hat vier Glieder, und jedes Glied ist eine Beziehung, und der Agent kann ihr nur folgen, wenn die Beziehungen niedergeschrieben sind. Wenn sie es nicht sind, hat der Agent eine Temperatur und eine Zahl und keine Möglichkeit, sie zu verbinden, und er wird tun, was das MES tat: einen Alarm auslösen und warten.

Es gibt ein viertes Ding in der Form, und es ist die Zeit. Eine Probe ist ein Wert zu einem Zeitpunkt. Ein Ereignis ist ein Zustandswechsel mit einem Anfang und einem Ende: Die Maschine stoppte um 03:12 und startete um 03:21. Die meisten Werke speichern Proben und leiten Ereignisse ab, und die Ableitung ist der Ort, an dem die Streitigkeiten passieren, weil ein Stopp von neun Minuten und ein Stopp von neun Minuten und einer Sekunde für eine Person derselbe Stopp sind und für einen Bericht zwei verschiedene Datensätze. Der Agent braucht das Ereignis, weil das Ereignis ist, worum es bei einer Entscheidung geht, und das Ereignis muss mit seinem Grund gespeichert werden und nicht nur mit seiner Dauer.

Das letzte Stück der Form ist das, was Daten zu einem Lehrer macht. In einem Werk, das dasselbe Produkt gut herstellt, sind einige Chargen besser als andere, und der Unterschied ist kein Geheimnis: Es ist eine Reihe von Bedingungen, die vorhanden waren und nicht als wichtig aufgezeichnet wurden. Die Industrie nennt die besten davon die Goldcharge, ein Begriff, der aus der Gärung kommt und sich auf alles ausgebreitet hat. Eine Goldcharge ist ein beschriftetes Beispiel, und ein beschriftetes Beispiel ist das, was ein Modell braucht. Das Werk hat sie jahrelang generiert, im Historiker, unbeschriftet, neben zweihundertfünfzig Millionen Nullen.

## Der Einwand wegen vierzigtausend Tags

Der Einwand ist der, den ich von jedem IT-Manager höre, der dies schon einmal durchgemacht hat, und er ist völlig vernünftig.

*Semantik ist ein Luxus. Wir haben vierzigtausend Tags, sechstausend davon sind aktiv, und kein Budget, um sie zu benennen. Sie bitten uns, zwei Jahre mit einem Namensprojekt zu verbringen, bevor wir eine einzige Entscheidung bekommen. Und der Knowledge Graph ist ein Anbieter-Diagramm, das zu einer Datenbank wird, die niemand abfragt.*

Beide Hälften haben recht, und beide Hälften haben eine Antwort, die nicht „mach es trotzdem“ lautet.

Die erste Antwort ist, dass Sie nicht vierzigtausend Tags benennen. Sie benennen die Assets, und dann benennen Sie die Signale, von denen das Entscheidungsinventar abhängt. Bei Acque Alpina ergab das Inventar dreiunddreißig Entscheidungen, und die Signale, die diese Entscheidungen benötigen, beliefen sich auf etwa vierhundert. Vierhundert Tags mit einer Einheit, einem Bereich und einer Beziehung sind einen Monat Arbeit für zwei Personen, nicht zwei Jahre. Die anderen fünftausendsechshundert können mit einem generierten Namen und ohne erklärte Bedeutung im Namensraum bleiben, und das ist ehrlich: Sie stehen für eine zukünftige Frage zur Verfügung, und niemand hat behauptet, dass sie etwas bedeuten.

Die zweite Antwort ist, dass der Graph seinen Platz verdienen muss, indem er eine Frage beantwortet, die die Hierarchie nicht kann. Bei der Glashütte war die Frage: Welche Chargen der letzten neunzig Tage verwendeten Scherben von dem Lieferanten, dessen Material sich im März geändert hat? Diese Frage hat keine Antwort in einem Baum, und sie dauerte elf Minuten, um in einem Graphen beantwortet zu werden, und die Antwort änderte eine Kaufentscheidung. Wenn ein Werk keine solche Frage benennen kann, sollte es keinen Graphen bauen. Es sollte den Namensraum bauen und aufhören, und das Geld, das es spart, ist echt.

Es gibt eine dritte Antwort, und es ist die, auf der ich bestehen würde. Die Form der Daten ist kein Projekt mit einem Ende. Es ist eine Gewohnheit, die das Werk beibehält, so wie es einen Kalibrierungsplan beibehält. Jede neue Maschine fügt Tags hinzu. Jeder neue Kunde fügt eine Beziehung hinzu. Wenn niemand die Form besitzt, verfällt sie, und in fünf Jahren wird das Werk ein zweites `AI_1047` haben, und es wird ein anderer Geber sein, und die Nullen werden neu sein.

## Was der Agent braucht

Ich möchte mit dem schließen, was der Agent tatsächlich mit all dem tut, weil die Form leicht für eine ästhetische Vorliebe gehalten werden kann.

Um drei Uhr morgens, in der Glashütte, sieht der Agent eine Drift auf Ofenzone vier. Er hat eine Temperatur, was ein Signal ist. Er hat eine Zone, was ein Tag mit einer Einheit und einem Bereich ist. Er hat die Charge, die vor einer halben Stunde geladen wurde, das Scherbenverhältnis dieser Charge, den Lieferanten dieser Scherben, den laufenden Auftrag, den wartenden Kunden und die letzten vier Male, als dies passierte, mit dem, was getan wurde und was es kostete. Das sind Beziehungen, und sie sind der Unterschied zwischen einem Alarm und einer Entscheidung.

Nichts davon ist möglich, wenn die Charge ein String in einem Kommentarfeld ist, der Scherbenlieferant ein Name in einer Bestellung, die nie mit der Charge verknüpft wurde, und die Zone `AI_1047` heißt. Der Agent ist nicht magisch. Er ist ein Reasoner mit einem Gedächtnis, und ein Reasoner ohne Form ist eine Maschine, die selbstbewusste Sätze über nichts produziert.

Bei Acque Alpina, bevor wir die Halle verließen, bat Irene den Wartungstechniker, den Download zu planen, der `AI_1047` aus dem Programm entfernt. Er sagte, er würde es tun, bei der Sommerabschaltung. Dann sagte er etwas Besseres: „Aber wir sollten prüfen, wie viele andere so sind.“

Sie prüften. Es waren einundsechzig. Das ist die Zahl, die ich auf die erste Seite jedes Datenprojekts setzen würde: nicht vierzigtausend Tags, nicht acht Jahre Historie, sondern einundsechzig Kanäle, die eine Zahl schreiben, die seit 2018 niemand angesehen hat. Das Werk braucht keinen größeren See. Es braucht eine kleinere Lüge.

Jetzt kann der Agent das Werk sehen, und das Werk kann in seinen eigenen Worten gefragt werden. Die nächste Frage ist, was der Agent beobachtet, und wie oft er entscheidet, und was er um drei Uhr morgens tut, wenn niemand wach ist, um konsultiert zu werden.
