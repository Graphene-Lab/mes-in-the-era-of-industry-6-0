# Anhang A --- Ein Glossar der neuen Sprache

Der Vokabular der Fertigungssoftware ist alt, entlehnt und schlecht übersetzt. Dieses Glossar definiert die Begriffe, wie dieses Buch sie verwendet, in einfacher Sprache, mit dem Kapitel, in dem der Begriff seine Arbeit verrichtet.

**Agent.** Ein Softwaresystem, dem ein Ziel gegeben wird, das es in Schritte zerlegt, Werkzeuge auswählt, handelt, das Ergebnis beobachtet und den Plan anpasst. In diesem Buch ist ein Agent kein Chatbot mit einem längeren Prompt. Es ist ein System mit Autorität innerhalb eines Umschlags, einem Speicher und einem Protokoll.

**AgentBridge.** Der Host und die Plugins, die einen Agent innerhalb eines Unternehmens ausführen lassen. Es läuft auf der eigenen Hardware des Unternehmens, spricht die OpenAI API zu Clients, stellt MCP für Interoperabilität bereit, beantwortet das Telefon über SIP und gibt dem Agenten kompilierte Bibliotheken als Werkzeuge. Es ist der Gegenstand der Kapitel 5, 7, 8 und 11.

**API-Gateway.** Die einzelne Tür, durch die ein Client auf die Dienste eines Systems zugreift. Es ist der Ort, an dem Identität, Ratenbegrenzungen und Audits einmal durchgesetzt werden können, anstatt in jedem Dienst. Kapitel 13.

**Ist-Datensatz.** Der Datensatz dessen, was tatsächlich hergestellt wurde: Materialien, Parameter, Maschinen, Personen, Zeiten, Ergebnisse. Es ist das, was ein Prüfer nachträglich verlangt. Das MES existiert, um es zu erstellen; die Argumentation dieses Buches ist, dass das Erstellen nicht ausreicht.

**ATO (assemble-to-order).** Eine Produktionsform, bei der das Produkt aus Standardmodulen aufgebaut wird, nachdem die Kundenbestellung die Konfiguration festgelegt hat. Kapitel 18.

**B2MML.** Business To Manufacturing Markup Language, die XML-Implementierung des ISA-95-Vokabulars. Es ist, wie ein ERP und ein MES Aufträge, Zeitpläne und Berichte austauschen können, ohne einen privaten Dialekt zu erfinden.

**Chargenprotokoll (EBR und MBR).** Der Master Batch Record ist das genehmigte Rezept und seine Anweisungen; das Electronic Batch Record ist die unterzeichnete, fortlaufende Aufzeichnung einer Ausführung davon. Kapitel 15.

**BOM (bill of materials).** Die Liste der Teile, die in ein Produkt eingehen, angeordnet in Ebenen. Nach oben gelesen beschreibt es das Produkt; nach unten gelesen sagt es, was zu kaufen und zu fertigen ist. Bei engineer-to-order-Arbeit gehört es zur Bestellung, nicht zum Katalog. Kapitel 2 und 16.

**Rüsten.** Die Arbeit, eine Linie oder Maschine von einem Produkt, Format oder Code auf einen anderen umzustellen. In der Hochvolumenproduktion ist es einer der größten kontrollierbaren Verluste. Kapitel 14.

**Critical Chain.** Eine Planungsmethode, die die wichtigen Termine schützt, indem sie den Puffer auf die Kette abhängiger Aufgaben konzentriert, anstatt auf jede Aufgabe. Kapitel 16.

**Entscheidungsumschlag.** Die schriftliche Grenze dessen, was ein Agent ohne Nachfrage entscheiden darf: Geld, Zeit, Sicherheit, Kundenversprechen. Es ist ein Geschäftsdokument, keine Softwareeinstellung. Kapitel 6 und 27.

**Entscheidungslatenz.** Die Zeit zwischen dem Moment, in dem eine Tatsache erkennbar wird, und dem Moment, in dem eine Entscheidung getroffen wird. Es ist die Größe, die dieses Buch in den Mittelpunkt der Ökonomie stellt. Kapitel 28.

**Digitaler Zwilling.** Ein lebendiges Modell des Werks, gespeist vom Werk, verwendet, um eine Entscheidung zu testen, bevor man dafür bezahlt. Kein 3D-Bild. Kapitel 24.

**Disposition.** Das Senden der nächsten Arbeit an eine Station, einen Bediener oder ein Arbeitszentrum, in der Reihenfolge, die der Plan vorsieht. Kapitel 10.

**ECN (engineering change notice).** Der formelle Akt des Änderns eines Designs, mit den Dokumenten, den Teilen und den bereits in Produktion befindlichen Einheiten, die alle in Einklang gebracht werden. Kapitel 16.

**Edge Computing.** Verarbeitung an oder in der Nähe der Maschine, sodass eine Entscheidung in Millisekunden getroffen werden kann und eine unterbrochene Verbindung zur Cloud überlebt. Kapitel 7 und 9.

**ETO (engineer-to-order).** Eine Produktionsform, bei der jede Bestellung ein Projekt mit eigenem Design, BOM, Routing und Historie ist. Kapitel 16.

**Genealogie.** Die Eltern-Kind-Beziehung zwischen Materialien, Komponenten und Fertigwaren: Welches Los in welche Charge ging, welche Komponente in welche Einheit. Kapitel 15, 18 und 19.

**Goldene Charge.** Die Charge, deren Bedingungen das beste Ergebnis erzeugten, erfasst, sodass die Bedingungen erkannt und reproduziert werden können. Kapitel 24.

**Historian.** Die Datenbank, die zeitgestempelte Prozessdaten über Jahre hinweg aufbewahrt, mit der Frequenz, mit der das Werk sie produziert. Es ist ein Gedächtnis, kein Urteil. Kapitel 1 und 9.

**IEC 62443.** Die Familie von Standards für die Sicherheit industrieller Automatisierungs- und Steuerungssysteme. Es ist die Referenz für Segmentierung, Zonen, Leitungen und Härtung. Kapitel 7.

**ISA-88 / IEC 61512.** Der Standard für Chargensteuerung: Rezepte, Verfahren, Einheiten und das Modell, das das Produkt von dem Werk trennt, das es herstellt. Es ist die Grammatik hinter dem Master Batch Record. Kapitel 15.

**ISA-95 / IEC 62264.** Der Standard, der die Fabrik in Ebenen organisiert, vom Prozess auf Ebene null bis zum ERP auf Ebene vier, mit Fertigungsabläufen auf Ebene drei. Veröffentlicht im Jahr 2000. Kapitel 1 und 2.

**JWT.** JSON Web Token, ein signiertes Token, das Identität und Berechtigungen trägt. Es ist, wie ein Agent als Benutzer eines ERP handeln kann, ohne die Datenbank zu erhalten. Kapitel 13.

**Kill-Switch.** Die Steuerung, die die Autorität eines Agents sofort stoppt, ohne zu verhandeln und ohne auf ein ordnungsgemäßes Herunterfahren zu warten. Es ist die letzte der fünf Steuerungen in Kapitel 27 und die, die getestet werden muss, bevor sie benötigt wird.

**Wissensgraph.** Ein Gedächtnis von Entitäten und Beziehungen --- Auftrag, Material, Maschine, Person, Fehler, Dokument ---, das es einer Frage erlaubt, von einem Symptom zu einer Ursache zu gehen. Kapitel 25.

**Little's Law.** Die Beziehung zwischen Arbeit in Bearbeitung, Durchsatz und Zykluszeit: WIP gleich Durchsatz mal Zykluszeit. Es verwandelt eine Produktionsgewohnheit in ein arithmetisches Versprechen. Kapitel 10 und 28.

**MCP (Model Context Protocol).** Eine standardisierte Möglichkeit für ein Modell, auf Werkzeuge und Daten außerhalb seiner selbst zuzugreifen. In AgentBridge ist es ein Interoperabilitätskanal, nicht die interne Architektur, und in diesem Buch ist es auch eine Governance-Grenze: Es definiert, was der Agent berühren darf. Kapitel 5 und 27.

**MES (manufacturing execution system).** Software, die die Umwandlung von Rohmaterialien in Fertigwaren verfolgt und dokumentiert, auf Ebene drei von ISA-95. Das Akronym wurde Anfang der 1990er Jahre geprägt. Kapitel 1 und 2.

**MES-Tool.** Das firmenbezogene Plugin, das dem Agenten Hände in den eigenen Datenformaten, Protokollen und Dokumenten dieses Unternehmens gibt. Es wird nach einer Studie des Unternehmens gebaut, nicht davor. Kapitel 8.

**MOM (manufacturing operations management).** Der kollektive Name für die Systeme auf ISA-95-Ebene drei: MES, Laborsysteme, Lagerhaltungssysteme, Instandhaltungssysteme. Es ist das, was der Standard die Ebene nennt, bevor es ein Produkt wird. Kapitel 1.

**mTLS (mutual TLS).** Eine Verbindung, bei der beide Seiten ein Zertifikat vorlegen, sodass ein Dienst nicht nur weiß, dass der Kanal verschlüsselt ist, sondern auch, wer am anderen Ende ist. Kapitel 7.

**OEE (overall equipment effectiveness).** Verfügbarkeit mal Leistung mal Qualität. Definiert von Seiichi Nakajima im Jahr 1982 als Teil der totalen produktiven Instandhaltung. Die Behauptung, dass 85 Prozent „weltklasse“ sind, ist ein Mythos, der in den Ruhestand geschickt werden sollte. Kapitel 10 und 14.

**OODA-Schleife.** Beobachten, orientieren, entscheiden, handeln: John Boyds Beschreibung, wie ein Kampfpilot oder eine Fabrik eine sich ändernde Situation schneller in Aktion umsetzt als die andere Seite. Kapitel 5.

**OPC UA.** Der plattformunabhängige industrielle Kommunikationsstandard, veröffentlicht im Jahr 2006 und standardisiert als IEC 62541. Es ist, wie ein Werk seine Daten mit einem Namen und einem Typ, nicht nur einer Nummer, verfügbar macht. Kapitel 9.

**PLC (programmable logic controller).** Der industrielle Computer, der die Steuerungsschleife auf Ebene eins schließt, erfunden im Jahr 1969, um Relaisfelder zu ersetzen. Er ist schnell, deterministisch und bewusst schmal. Kapitel 2.

**Plugin.** In AgentBridge, eine kompilierte .NET-Assembly im `Tools/`-Ordner, deren Methoden zu den Werkzeugen des Agents werden. Sie wird im Prozess geladen, ihre Schnittstelle wird aus dem Code abgeleitet, und sie kann während des laufenden Systems hinzugefügt werden. Kapitel 8.

**RAG (retrieval-augmented generation).** Ein Muster, bei dem ein Modell eine Auswahl von Dokumenten erhält, bevor es antwortet. Es ist nützlich, und es ist nicht dasselbe wie ein deterministischer Speicher: Die Auswahl ist eine zweite Inferenz und kostet Token und Zeit. Kapitel 5.

**RAMI 4.0.** Die deutsche Referenzarchitektur für Industrie 4.0, veröffentlicht als DIN SPEC 91345 im Jahr 2016. Sie gibt dem Stapel ein Vokabular, keine Entscheidung. Kapitel 3.

**Red Teaming.** Absichtliches Angriffen eines Systems oder seiner Regeln, um den Fall zu finden, in dem es versagt, bevor ein Kunde es tut. Kapitel 27.

**SCADA (supervisory control and data acquisition).** Das System auf Ebene zwei, das einen Prozess überwacht und ihn einem Bediener präsentiert. Es ist ein Kontrollraum, kein Entscheidungsträger. Kapitel 1.

**SPC (statistical process control).** Die Verwendung von Kontrollkarten, eingeführt von Walter Shewhart im Jahr 1924, um einen Prozess, der variiert, von einem Prozess zu unterscheiden, der sich geändert hat. Kapitel 14.

**Taktzeit.** Der Rhythmus, der durch die Nachfrage vorgegeben wird: verfügbare Produktionszeit geteilt durch die Menge, die der Kunde benötigt. Das deutsche Wort für den Schlag eines Metronoms. Kapitel 14.

**Werkzeug.** In diesem Buch die Einheit der Fähigkeit, die einem Agent gegeben wird: eine Methode, eine Bibliothek, eine Berechtigung. Ein Werkzeug ist kein Skript und kein Endpunkt; es ist eine Funktion, die der Agent aufrufen kann und deren Ergebnis er sehen kann. Kapitel 5 und 8.

**UNS (unified namespace).** Eine kohärente Namens- und Datenebene über OT und IT hinweg, sodass jedes Signal einen Pfad und eine Bedeutung hat. Kapitel 9.

**WIP (work in progress).** Das Material, das in die Produktion eingetreten ist und noch nicht zu Fertigwaren geworden ist. Seine Menge ist ein Versprechen über die Zeit. Kapitel 10 und 17.

**21 CFR Part 11.** Die US-Verordnung, erlassen im Jahr 1997, für elektronische Aufzeichnungen und elektronische Signaturen in regulierter Fertigung. Es ist der Grund, warum ein elektronisches Chargenprotokoll einen Audit-Trail und eine Signatur hat. Kapitel 15.
