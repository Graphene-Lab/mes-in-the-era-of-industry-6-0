# Kapitel 13 --- Der Handschlag mit dem ERP

Paolo Valli steht vor dem Bildschirm im Büro über dem Laden bei Officine Valli in Brescia, mit einer Tasse Kaffee in der einen Hand und einem Ausdruck in der anderen. Es ist 7:10 Uhr an einem Montag im November, und er tut das, was Inhaber von Lohnfertigungsbetrieben an Montagmorgen tun: die Geschichten in Einklang bringen, die nicht übereinstimmen.

Die erste Geschichte steht in Odoo. Es gibt neun offene Fertigungsaufträge, drei davon für denselben Kunden, einen Hersteller von Industrieöfen in Parma. Die zweite Geschichte ist auf dem Ausdruck, einer Kommissionierliste vom Freitagnachmittag, und besagt, dass das Lagergehäuse für Auftrag 4471 empfangen und eingelagert wurde. Die dritte Geschichte ist im Regal, wo zwölf Lagergehäuse liegen und die Kommissionierliste vierzig sagt, und die Diskrepanz ist kein Rätsel: Die Wareneingangsbuchung erfolgte am Freitag um 16:40 Uhr, als der Lkw ankam, und das Material lag noch auf der Palette an der Tür, weil der Gabelstaplerfahrer nach Hause gegangen war.

In diese vier Geschichten trifft um 7:12 Uhr eine vierte per E-Mail ein. Der Kunde in Parma hat einen Liefertermin um eine Woche vorverlegt, weil eine Linie in seinem eigenen Werk verzögert wurde und er das Gestell früher benötigt, als er dachte. Die E-Mail ist höflich und sie ist keine Bitte.

Und eine fünfte Geschichte steht bereits in Odoo, eingetragen am Freitag vom Wartungstechniker: das Fünf-Achsen-Bearbeitungszentrum ist für einen Spindelservice am Donnerstag von acht bis vierzehn Uhr gebucht.

Fünf Geschichten, keine davon falsch, und ein Mann mit einer Tasse Kaffee. Dies ist der gewöhnliche Zustand der Grenze zwischen dem ERP und dem Werk, und es ist der gewöhnliche Zustand seit dem ersten MRP-System, das in den 1970er Jahren seinen ersten Ausnahmebericht ausdruckte.

Der Agent liest alle fünf in etwa vier Sekunden, weil vier davon in derselben Datenbank sind und die fünfte eine E-Mail ist, die in eine Änderungsanfrage geparst wurde. Dann tut er das, was ein Mensch mit einem Whiteboard und einem Telefon tut, und er tut es in einer Form, die Paolo überprüfen kann.

Er schlägt eine neue Sequenz vor. Auftrag 4471 rückt auf Mittwoch, was möglich ist, weil die Lagergehäuse bis neun Uhr eingelagert werden können und das Fünf-Achsen-Zentrum bis Donnerstag frei ist. Auftrag 4468, der am Donnerstagmorgen auf dem Fünf-Achsen-Zentrum laufen sollte, rückt auf das Drei-Achsen-Zentrum, weil seine Toleranz es zulässt und die Rüstung bereits geladen ist. Auftrag 4473, derjenige, über den der Kunde in Parma nicht gefragt hat, verschiebt sich um zwei Tage, und der Agent sagt dies ausdrücklich, mit dem Namen des Kunden und der Strafklausel, weil ein Vorschlag, der seine Kosten verbirgt, kein Vorschlag ist.

Dann tut er etwas, das ich als das Kennzeichen eines Systems betrachte, das ordnungsgemäß gebaut wurde. Er sagt, was er nicht entscheiden kann. Die Verschiebung bei 4473 berührt ein Versprechen innerhalb des vierzehntägigen Fensters, und der Umschlag bei Officine Valli besagt, dass ein Versprechen innerhalb von vierzehn Tagen Paolo gehört. Also schlägt der Agent vor, kalkuliert die Verschiebung mit vierhundert Euro Kulanz und einem Telefonanruf und wartet.

Paolo liest den Vorschlag etwa neunzig Sekunden lang. Er akzeptiert die ersten beiden Verschiebungen, lehnt die dritte ab und tippt einen Grund: Der Kunde bei 4473 ist derjenige, der in dreißig Tagen bezahlt und sich nie beschwert, und Paolo würde lieber zwei Stunden Überstunden in Kauf nehmen, als diesen Anruf zu tätigen. Die Ablehnung wird mit seinem Namen und seinem Grund aufgezeichnet, und wenn der Agent das nächste Mal einen ähnlichen Konflikt sieht, wird er wissen, dass dieser Kunde schützenswert ist.

Das ist der Handschlag. Kein Rohr, kein nächtlicher Batch, keine Schnittstellenspezifikation in einem Ordner. Ein Vorschlag, ein Kostenpunkt, eine Entscheidung und eine Aufzeichnung.

## Was Odoo tatsächlich hat

Das ERP in dieser Szene ist Odoo, das 2005 von Fabien Pinckaers gegründet wurde, unter einem anderen Namen startete und zwanzig Jahre damit verbracht hat, das ERP zu werden, das kleine und mittlere Hersteller tatsächlich installieren. Es ist Open Source in der Community Edition und modular auf eine Weise, die für dieses Kapitel wichtig ist: Die Fertigungsfunktionen sind kein Monolith, sondern eine Reihe von Apps, die zusammen oder einzeln installiert werden können.

Der Kern ist die Manufacturing-App, und sie ist um die Objekte organisiert, die ein Betrieb tatsächlich verwendet. Ein Fertigungsauftrag ist die Anweisung, eine Menge eines Produkts bis zu einem Datum herzustellen, und er ist die Einheit, an der alles andere hängt. Eine Stückliste ist die Liste der Komponenten und Operationen, die der Auftrag verbraucht, und Odoo unterstützt sie auf mehreren Ebenen, einschließlich Kits, die bei der Lieferung und nicht im Werk zusammengebaut werden. Ein Arbeitszentrum ist eine Ressource mit Kapazität und Kosten, und ein Arbeitsauftrag ist eine Operation eines Fertigungsauftrags, die einem Arbeitszentrum zugewiesen ist, mit einer Dauer und einer Sequenz. Die Shop Floor-App ist die Tablet-Ansicht dieser Arbeitsaufträge, wo ein Bediener einen Start, eine Pause, eine Menge und Ausschuss registriert und wo die Zeiterfassung stattfindet. Der Master Production Schedule ist der grobe Plan, der über den Aufträgen sitzt und die Frage beantwortet, wie viel von was in welcher Woche.

Um den Kern herum sind vier weitere Apps hier wichtig. Quality hat Kontrollpunkte, Qualitätsprüfungen und Qualitätswarnungen: Ein Kontrollpunkt ist ein Schritt im Prozess, an dem eine Prüfung stattfinden muss, eine Prüfung ist die Messung, und eine Warnung ist das, was das System tut, wenn die Messung fehlschlägt. Maintenance verwaltet den Präventivplan und die Anfragen, woher der Donnerstags-Spindelservice kam. PLM hält die Ingenieurseite, mit technischen Änderungsaufträgen, die eine Revision einer Zeichnung mit dem Produkt und der Stückliste verbinden. Und Barcode ist die App, die einen Handscanner in eine Schnittstelle verwandelt, was in einem Lohnfertigungsbetrieb oft der Unterschied zwischen einer Aufzeichnung, die existiert, und einer Aufzeichnung ist, die am Ende der Schicht auf eine Karte geschrieben wird.

Zwei weitere Dinge gehören auf diese Liste, und eines davon ist ein kleiner Scherz, den Odoo der gesamten Branche spielt. Das erste ist die IoT-Box, ein kleines Gerät, das Maschinen und Waagen mit Odoo verbindet, und das Odoos eigene Dokumentation unter der Überschrift MES einordnet. Das ist kein Anspruch, dass Odoo ein Manufacturing Execution System im Sinne dieses Buches ist. Es ist ein Eingeständnis, dass die Grenze dort ist, wo die Arbeit ist, und dass ein Unternehmen, das ein ERP verkauft, irgendwann gebeten wird, die Maschine zu erreichen, und es mit einer Box erreichen wird.

Das zweite ist, dass all dies eine Datenbank ist, und das ist die Tatsache, die den Handschlag möglich macht. Der Auftrag, die Stückliste, das Arbeitszentrum, das Wartungsfenster, der Bestand, die Kosten und der Kunde befinden sich in denselben Tabellen, und die Ereignisse des Werks können ohne ein Integrationsprojekt mit ihnen verknüpft werden. Wenn der Agent vorschlägt, Auftrag 4471 auf Mittwoch zu verschieben, gleicht er nicht zwei Systeme ab. Er liest ein System und ein Regal.

## Runter und Rauf

Die Schnittstelle zwischen dem ERP und dem Werk hat einen Wortschatz, und der Wortschatz ist älter als die meiste Software, die ihn verwendet.

ISA-95, veröffentlicht im Jahr 2000 und international standardisiert als IEC 62264, definiert die Objekte, die die Grenze zwischen Ebene 3, wo die Fertigungsoperationen leben, und Ebene 4, wo das Unternehmen lebt, überschreiten. Ein Produktionsauftrag geht runter. Ein Produktionsplan geht runter. Eine Produktionsleistung kommt rauf, mit den Mengen, den Zeiten, den Verbräuchen, dem Ausschuss und den Qualitätsergebnissen. Eine Materialcharge geht als Versprechen runter und kommt als Tatsache rauf. Der Standard ist trocken und es lohnt sich, ihn zu lesen, weil er Streitigkeiten beilegt, die sonst alle sechs Monate wiederkehren: Ein Auftrag ist kein Plan, ein Verbrauch ist kein Ausschuss, und ein Arbeitsauftrag ist kein Arbeitszentrum.

Es gibt eine XML-Form dieses Wortschatzes, genannt B2MML, gepflegt von MESA International, die die ISA-95-Objekte als Schemas kodiert, damit zwei Systeme einen Auftrag ohne ein Meeting austauschen können. Die meisten modernen Integrationen verwenden B2MML nicht direkt; sie verwenden eine REST-API und JSON, und der Wortschatz überlebt in den Feldnamen. Was wichtig ist, ist nicht der Umschlag. Es ist, dass beide Seiten übereinstimmen, was ein Auftrag ist und wann er keiner mehr ist.

Abwärts ist der Verkehr klein und es geht meist um Absicht: Aufträge, Mengen, Termine, Prioritäten, die Stückliste, die Fertigungsroute, die Spezifikation des Kunden, die Kostenkennzahl. Aufwärts ist der Verkehr groß und es geht meist um Beweise: Was verbraucht wurde, was produziert wurde, was verschrottet wurde, wann die Maschine stoppte, welcher Bediener angemeldet war, welche Parameter aufgezeichnet wurden, welche Prüfung bestanden oder nicht bestanden hat, und was das alles gekostet hat.

Der Mechanismus, der es trägt, ist eine API, und die Art und Weise, wie der Agent diese API verwendet, ist der Teil dieses Kapitels, den ich einem Prüfer vorlegen würde.

Der Agent schreibt nicht in die Datenbank. Er hat keine SQL-Verbindung, keine Zugangsdaten für den Datenbankserver und keine Fähigkeit, eine Zeile einzufügen. Er authentifiziert sich als benannter Benutzer – ein für ihn erstellter Benutzer, mit einem Namen, der sagt, was er ist, und einem Satz von Zugriffsrechten, die eine Person bewusst erteilt hat – und er präsentiert bei jedem Aufruf ein Token. In einer Bereitstellung, bei der Odoo von einem API-Gateway vorgelagert wird, ist dieses Token ein JWT, ein JSON Web Token, signiert vom Gateway und kurzlebig, sodass ein gestohlenes Token nach Minuten abläuft. In einer Bereitstellung, bei der der Agent direkt mit Odoo spricht, ist das Token der API-Schlüssel, den Odoo für diesen Benutzer in seinen neueren Versionen ausgibt, präsentiert als Bearer-Token bei jeder Anfrage. Auf jede Weise ist der Effekt derselbe: Jeder Aufruf kommt bei Odoo als Anfrage eines Benutzers an, und Odoo wendet die Regeln an, die das Unternehmen für diesen Benutzer geschrieben hat.

Dieser letzte Satz ist das gesamte Argument, und er verdient es, ausgepackt zu werden. Wenn der Agent einen Verbrauch von vierzig Lagergehäusen gegen Auftrag 4471 registriert, tut Odoo das, was es für einen Menschen tut, der denselben Verbrauch registriert. Es prüft, ob der Benutzer in diesen Auftrag schreiben darf. Es prüft, ob der Standort den Bestand hat. Es erstellt die Lagerbewegung, aktualisiert die Bewertung und schreibt den Buchungssatz, wenn das Unternehmen so konfiguriert ist. Es wendet die Mehr-Mandanten-Regeln an, wenn die Gruppe mehr als eine Rechtspersönlichkeit hat. Und es schreibt eine Zeile in den Audit-Trail mit dem Namen des Benutzers und der Zeit.

Ein direkter Datenbankschreibvorgang tut nichts davon. Er setzt eine Zahl in eine Spalte, und die Zahl ist nun in der Datenbank wahr und überall sonst falsch: Der Bestand ist falsch, die Bewertung ist falsch, der Buchungssatz existiert nicht, und der Audit-Trail sagt, dass sich etwas geändert hat, wenn er überhaupt etwas sagt. Ich habe ein Werk gesehen, wo eine Integration zwei Jahre lang Verbräuche direkt schrieb, und die Jahresinventur war um einen Betrag falsch, den drei Personen sechs Wochen brauchten, um zu finden, und die Ursache war eine Rundungsregel, die Odoo anwendet und die Integration nicht.

![Diagramm](../../assets/diagrams/d13-erp-boundary.DE.svg)

## Die Teile, die ersetzt werden können

Der Handschlag ist nicht ein Programm. Es ist eine Reihe von Diensten, jeder mit einem Vertrag: das API-Gateway, das den Agenten authentifiziert, der Historiker, der antwortet, was das Werk gemessen hat, die Dokumenten-Engine, die einen Auftrag in ein PDF verwandelt, die Sprachbrücke, die einen Anruf in eine Transkription verwandelt, die Odoo-Instanz, die die Transaktion besitzt. Jeder von ihnen kann ersetzt werden, ohne die anderen umzuschreiben, und das ist, was Komposabilität in der Praxis bedeutet. Es ist auch, warum das Wort Microservice in diesem Kapitel keine Mode ist: Ein Dienst ist klein genug, um von einer Person verstanden, ersetzt und getestet zu werden, und der Vertrag zwischen zwei Diensten ist das Einzige, was stabil bleiben muss.

Interoperabilität ist dieselbe Idee von außen betrachtet. Das Werk kauft keinen Monolithen und passt sich ihm an; es behält Odoo für das Geld, den Historiker für den Prozess, die Dokumenten-Engine für das Gesetz, und bittet den Agenten, sie zu komponieren. Die Komposition ist das Produkt. Die Dienste sind die Teile.

## Die drei Eigentümer

Die Grenzstreitigkeiten sind immer dieselben drei, und die Tabelle ist der kürzeste Weg, sie beizulegen.

| Objekt | Das ERP besitzt | Das MES besitzt | Der Agent besitzt |
|---|---|---|---|
| Auftrag | Das kommerzielle Versprechen: Menge, Preis, Datum, Kunde, Bedingungen | Die Route und die Operationen, die es erfüllen werden | Die Wahl, welcher Auftrag als Nächstes läuft, wenn zwei nicht beide können |
| Verbrauch | Die Lagerbewegung, die Bewertung, die Kosten | Das tatsächlich entnommene Material, nach Los, an der Maschine | Die Substitution, wenn das angegebene Los nicht da ist |
| Ausschuss | Die finanzielle Konsequenz und die Gutschrift | Das Ereignis, der Grundcode, die Menge, der Beweis | Die Entscheidung, anzuhalten, nachzuarbeiten oder zu akzeptieren, innerhalb des Rahmens |
| Plan | Das Datum, das dem Kunden versprochen wurde | Die Sequenz, die diese Woche ausgeführt werden kann | Die Neuanordnung, wenn die Realität widerspricht |
| Qualität | Die Spezifikation und die Freigabe | Die Messung und die Abweichungsaufzeichnung | Die Sperre, wenn ein Parameter das Band verlässt |
| Kosten | Der Standard, der Istwert, die Abweichung | Die Stunden, die Verbräuche, die Stillstandzeiten | Der Trade-off zwischen zwei Kosten, bepreist |
| Aufzeichnung | Aufbewahrung und die Rechtspersönlichkeit | Die Ist-Genealogie | Die Zusammenstellung des Dokuments und die Anfrage um eine Unterschrift |

Liest man die drei Spalten von links nach rechts, erscheint die Regel, ohne ausgesprochen zu werden. Das ERP besitzt die Transaktion. Das MES besitzt das Ereignis. Der Agent besitzt die Entscheidung zwischen ihnen.

Eine Transaktion ist etwas, das eine finanzielle Konsequenz und eine rechtliche Identität hat: ein Auftrag, eine Rechnung, eine Lagerbewegung, eine Zahlung. Sie gehört ins ERP, weil das ERP der Ort ist, wo das Geld gezählt wird und wo der Prüfer hinsieht, und weil eine Transaktion, die in zwei Systemen existiert, eine Transaktion ist, die irgendwann doppelt gezählt wird.

Ein Ereignis ist etwas, das an einem Ort und zu einer Zeit passiert ist: Eine Maschine ist gestartet, eine Charge wurde beladen, eine Prüfung ist fehlgeschlagen, eine Palette wurde umwickelt. Es gehört ins MES, weil das MES der Ort ist, wo die Uhr des Werks ist, und weil die Auflösung des Ereignisses feiner ist als die Auflösung der Transaktion. Das ERP muss nicht wissen, dass der Ofen neun Minuten lang driftete. Es muss wissen, dass der Auftrag am Freitag abgeschlossen wurde und gekostet hat, was er gekostet hat.

Eine Entscheidung ist etwas, das einen Grund hat: Dies vor jenem laufen lassen, diese Charge zurückhalten, diesen Kunden anrufen, dieses Los ersetzen. Sie gehört dem Agenten, weil der Agent der Einzige der drei ist, der die Transaktion, das Ereignis und den Grund gleichzeitig sehen kann, und weil eine Entscheidung, die nirgendwo aufgezeichnet ist, eine Entscheidung ist, die von jemandem, der nicht weiß, dass sie schon einmal getroffen wurde, schlechter erneut getroffen wird.

Die Streitigkeiten lösen sich auf, wenn man fragt, welcher der drei ein bestimmtes Objekt ist. Der Plan ist der klassische Fall. Das ERP besitzt das Datum, weil das Datum ein Versprechen mit einem Preis ist. Das MES besitzt die Sequenz, weil die Sequenz von einer Rüstung, einem Werkzeug und einer Maschine abhängt, die das ERP nie gesehen hat. Der Agent besitzt die Neuanordnung, weil die Neuanordnung eine Entscheidung ist, die das eine gegen das andere abwägt, und der Trade-off muss von etwas getroffen werden, das beide Seiten sehen und sich danach erklären kann. Ein Werk, das dem ERP die Sequenz überlässt, bekommt einen Plan, der kommerziell korrekt und physikalisch unmöglich ist. Ein Werk, das dem MES das Datum überlässt, bekommt ein Versprechen, das die Werkstatt sich selbst gegeben hat.

## Der Einwand über den Angestellten

Der Einwand ist der, den ich von jedem Integrationsarchitekten bekomme, und er wird mit der besonderen Müdigkeit eines Menschen vorgetragen, der zwanzig Jahre lang gebeten wurde, zwei Systeme zum Reden zu bringen.

*Wenn der Agent als Benutzer über eine API handelt, haben Sie den teuersten Datenerfassungskleriker der Geschichte gebaut. Er tippt mit der Geschwindigkeit eines REST-Endpunkts. Er kann nichts tun, was eine Person mit einem Login nicht könnte. Und wenn die API nicht den Endpunkt hat, den Sie brauchen – und das tut sie nie – werden Sie drei Monate damit verbringen, ein Modul zu schreiben, um einen hinzuzufügen. Warum nicht direkt in die Datenbank schreiben und fertig sein?*

Die erste Hälfte ist wahr und es ist keine Beleidigung. Ein Angestellter ist genau das, was der Agent an der Grenze ist, und ein guter Angestellter ist eine ganze Menge wert. Der Wert liegt nicht im Tippen. Er liegt in der Tatsache, dass das Tippen in dem Moment des Ereignisses geschieht, mit den Beweisen angehängt, in der richtigen Reihenfolge, ohne an einem Freitagnachmittag vergessen zu werden.

Die zweite Hälfte ist der Punkt, an dem der Einwand nützlich wird. Die API ist langsamer als ein Datenbankschreibvorgang, und sie ist enger, und manchmal fehlt der eine Aufruf, den Sie brauchen. Das ist eine reale Kosten, und die Antwort ist nicht, sie zu umgehen. Die Antwort ist, dass der fehlende Endpunkt eine Entscheidung ist, die der Anbieter noch nicht getroffen hat, und der Weg, ihn zu bekommen, ist ein Modul, ein Controller oder ein Gespräch mit dem Anbieter, all dies lässt die Regeln intakt. Ein Umgehungsweg lässt die Regeln hinter sich, und die Regeln sind das Unternehmen.

Es gibt ein drittes zu sagen, und es geht um Verantwortlichkeit. Wenn der Agent über die API schreibt, sagt der Audit-Trail, dass ein benannter Benutzer eine benannte Sache zu einer benannten Zeit getan hat. Wenn eine Integration in die Datenbank schreibt, sagt der Audit-Trail, dass ein Prozess lief, und der Prozess hat keinen Namen, den ein Gericht akzeptieren wird. Eine Fabrik, nicht sagen kann, wer den Lagerbestand geändert hat, hat nichts automatisiert. Sie hat eine Person aus einer Aufzeichnung entfernt.

Die ehrliche Grenze ist diese: Ein Agent mit einem Benutzerkonto ist ein Benutzer, und einem Benutzer kann zu viel gegeben werden. Die Disziplin besteht darin, das Konto mit den minimalen Rechten zu erstellen, die die Werkzeuge benötigen, diese Rechte zu überprüfen, wenn sich die Werkzeuge ändern, und das Passwort des Kontos als ein Geheimnis mit einem Rotationsdatum zu behandeln, was dieselbe Disziplin ist, die ein Unternehmen auf einen menschlichen Administrator anwendet und weniger zuverlässig auf einen Roboter. Der Umschlag aus einem früheren Kapitel hat eine Zeile dafür: Was der Agent ohne Nachfrage tun darf. Die Zugriffsrechte sind die technische Form dieser Zeile, und sie sollten von derselben Person geschrieben werden, die den Umschlag geschrieben hat.

## Die Grenze als Vertrag

Eine Integration ist letztlich ein Vertrag, und ein Vertrag hat drei Teile.

Er hat einen Wortschatz: die Wörter, die beide Seiten für die Objekte verwenden, die hin und her gehen, einmal definiert, mit einer Einheit und einer Richtung. Auftrag, Operation, Verbrauch, Ausschuss, Kosten, Los, Freigabe. Ein Vertrag, dessen Wortschatz mehrdeutig ist, ist ein Vertrag, der verklagt wird, und die Klage heißt Abstimmungsbesprechung.

Er hat eine Uhr: den Moment, in dem jede Seite maßgeblich ist. Das ERP ist maßgeblich für das Datum, bis das MES eine Fertigstellung meldet; danach ist das MES maßgeblich für das, was hergestellt wurde, und das ERP ist maßgeblich für das, was es gekostet hat. Ein Vertrag ohne eine Uhr erzeugt zwei Systeme, die jeweils recht haben und sich widersprechen.

Und er hat einen Audit-Trail: eine Aufzeichnung dessen, was hin und her ging, wann, in welche Richtung und auf wessen Autorität. Nicht eine Protokolldatei, die nach sieben Tagen überschrieben wird. Eine Aufzeichnung mit der Aufbewahrungsfrist, die die Vorschrift verlangt, verknüpft mit dem Auftrag, zu dem sie gehört, sodass die Frage *Warum sagt diese Rechnung 23.760* beantwortet werden kann, indem man dem Weg zurück zum Lieferschein und der Chargenaufzeichnung und den neun Minuten folgt, in denen die Linie verlangsamt wurde.

Paolo akzeptiert den Plan um 7:31 Uhr. Die Lagergehäuse werden um 8:05 Uhr eingelagert, wenn der Gabelstaplerfahrer eintrifft, und der Agent bemerkt die Lagerbewegung und bestätigt, dass Auftrag 4471 am Mittwoch starten kann. Der Kunde in Parma erhält um 8:12 Uhr eine Bestätigung per E-Mail mit dem neuen Datum. Der Donnerstags-Spindelservice bleibt, wo er war, und die Drei-Achsen-Maschine bekommt einen Auftrag, den sie nicht erwartet hat, und die Rüstung wird am Dienstagnachmittag dorthin verlegt, weil der Agent sie dorthin verschoben hat.

Nichts davon ist dramatisch. Es ist ein Montagmorgen in einem Lohnfertigungsbetrieb mit neun Aufträgen und fünf Maschinen, und der Unterschied zwischen diesem Montag und den Montagen zuvor ist, dass die fünf Geschichten in einundzwanzig Minuten von einer Person mit einer Tasse Kaffee abgeglichen wurden, anstatt in zwei Stunden von einer Person mit einem Whiteboard, und dass der Grund für die Ablehnung bei 4473 niedergeschrieben ist und beim nächsten Mal noch da sein wird.

Die Anatomie ist vollständig. Die Cloud hält die Daten, das Werkzeug gibt dem Agenten Hände, die Daten haben eine Form, die Schleife läuft mit der Geschwindigkeit des Werks, die Stimme erreicht die Menschen, das Papier macht sich selbst, und das ERP und das Werk schütteln sich an einer Grenze die Hände, die beide verteidigen können.

Was bleibt, ist den ganzen Körper in Bewegung zu sehen, in zehn Fabriken, in zehn Formen der Produktion, an zehn Morgen, an denen das Unerwartete eintraf. Die erste davon ist eine Glashütte in der Provinz Bergamo, um 03:12 Uhr, mit einem Ofen, der zu driften begonnen hat.
