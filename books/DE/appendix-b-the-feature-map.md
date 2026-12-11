# Anhang B --- Die Feature Map


Dieser Anhang ist die Abrechnung. Jede Fähigkeit, die im Arbeitsbrief hinter diesem Buch aufgeführt ist --- die Liste, die ein ernsthaftes MES abdecken soll --- erscheint hier, mit einer Beschreibung in einfacher Sprache und dem Kapitel, in dem das Buch sie behandelt. Die Map ist keine Spezifikation und sie ist keine Punkteliste. Sie ist ein Weg für den Leser, von einer Fähigkeit, die ihm wichtig ist, zu dem Teil des Arguments zu gelangen, der sie behandelt.

Ein Wort zur Form der Liste. Der erste Teil sammelt die Fähigkeiten, die jedes Manufacturing Execution System haben soll, egal was es herstellt. Der zweite Teil sammelt die Fähigkeiten, die sich mit der Form der Produktion ändern: Eine Glashütte und eine Pharmafabrik brauchen nicht dasselbe MES, und der Unterschied ist keine Frage des Grades. Der letzte Abschnitt des zweiten Teils ist die Schlussfolgerung, die die Liste selbst impliziert: Es gibt kein universelles MES, nur ein Portfolio an Fähigkeiten, die auf ein Unternehmen zugeschnitten sind.

## Teil I --- Querschnittsfähigkeiten

### Ausführung und Produktionssteuerung

**Detaillierte Planung und Terminierung.** Aufträge in eine granulare Sequenz mit Material, Kapazität, Maschinen, Arbeitskräften und Priorität umwandeln. *Wo:* Kapitel 10 und 14.

**Zuweisung und Disposition von Arbeitsaufträgen.** Die richtige Anweisung an die richtige Station, den richtigen Bediener oder das richtige Arbeitszentrum senden. *Wo:* Kapitel 10 und 17.

**WIP-Management.** Echtzeit-Sichtbarkeit darüber, wo sich jeder Auftrag und jede Komponente tatsächlich befinden. *Wo:* Kapitel 10 und 17.

**Ressourcen- und Personalmanagement.** Maschinen, Ausrüstung, Fähigkeiten und Arbeitslast zuweisen, ohne etwas zu überlasten. *Wo:* Kapitel 10 und 26.


**Dokument- und Arbeitsanweisungssteuerung.** Die richtige Zeichnung, das richtige Verfahren und die richtige Anweisung an jede Operation liefern. *Wo:* Kapitel 12 und 26.

**End-to-End-Orchestrierung.** Aufträge, Materialien, Ressourcen, Qualität und Maschinen als einen Fluss koordinieren. *Wo:* Kapitel 10 und 13.


### Qualität und Rückverfolgbarkeit

**In-Prozess-Qualitätsmanagement.** Qualitätsparameter in Echtzeit überwachen, vom Wareneingang bis zum Endtest. *Wo:* Kapitel 14 und 19.

**Track and Trace, Genealogie.** Jede Komponente, nach Los, Seriennummer oder Charge, mit Operationen, Maschinen, Personen und Parametern verknüpfen. *Wo:* Kapitel 15, 18 und 19.

**Vollständige Rekonstruktion der Produktgeschichte.** Rückrufe, regulatorische Compliance und Ursachenanalyse aus der Aufzeichnung unterstützen. *Wo:* Kapitel 15 und 19.

**Prädiktive Qualität.** Vorbedingungen oder anomale Muster erkennen, bevor der Fehler auftritt. *Wo:* Kapitel 18 und 22.


**Korrelationsbasiertes Qualitätsmanagement.** Die Beziehungen zwischen Prozessparametern finden, die einem Fehler vorausgehen. *Wo:* Kapitel 22 und 25.


### Systemintegration und Orchestrierung

**Bidirektionale ERP-Integration.** Produktionsaufträge empfangen und Verbräuche, Fortschritt, Qualität und Kosten zurückmelden. *Wo:* Kapitel 13.

**Konnektivität zu Feldsystemen (OT).** Schnittstelle zu SPS, SCADA, IoT-Sensoren und Maschinen. *Wo:* Kapitel 9.

**APIs und Interoperabilität.** RESTful-Schnittstellen zu PLM, Lieferkette, Automatisierung und anderen Komponenten. *Wo:* Kapitel 9 und 13.

**Produktionsdaten-Hub.** Ein Ort, an dem Produktionsdaten und Dokumentation gesammelt und verteilt werden. *Wo:* Kapitel 7 und 9.


**Konfigurierbarkeit, Low-Code und No-Code.** Flows, Regeln und Schnittstellen anpassen, ohne jedes Mal ein Softwareprojekt zu starten. *Wo:* Kapitel 8 und 21.

**Interoperabilität und Komposibilität.** Modulare Integration in komplexe IT- und OT-Ökosysteme. *Wo:* Kapitel 8 und 13.


### Daten, Analytik und Leistung

**Automatisierte Datenerfassung.** Kontinuierliche Erfassung von Produktions-, Maschinenzustands- und Prozessdaten. *Wo:* Kapitel 9.

**Echtzeitanalyse.** Dashboards und Berichte, die schnell genug aktualisiert werden, um darauf zu reagieren. *Wo:* Kapitel 10 und 25.

**OEE-Berechnung.** Verfügbarkeit mal Leistung mal Qualität, automatisch berechnet. *Wo:* Kapitel 10 und 14.

**Echtzeit-Dashboards und Berichte.** KPI, Auftragsstatus und Produktionsleistung sichtbar, während sie sich ändern. *Wo:* Kapitel 10 und 25.


**Fortgeschrittene und prädiktive Analytik.** Geschichte und Modelle nutzen, um zu sagen, was wahrscheinlich als Nächstes passiert. *Wo:* Kapitel 22 und 25.

**Präskriptive und Prozessanalytik.** Engpässe identifizieren und die Aktion verschreiben, die sie entfernt. *Wo:* Kapitel 25.

**Prozessintelligenz.** Den Prozess so abbauen, wie er tatsächlich ausgeführt wird, und ihn mit dem Design vergleichen. *Wo:* Kapitel 25.

**Wissensgraph und Data Fabric.** Semantische Verknüpfungen zwischen Aufträgen, Materialien, Maschinen, Personen und Fehlern. *Wo:* Kapitel 25.


**Natürlicher Sprachzugriff auf Daten.** Den MES, den Historiker und die Analytik in gewöhnlichen Worten fragen. *Wo:* Kapitel 25.

**Automatische Berichts- und UI-Erzeugung.** Den operativen Bericht oder das Dashboard erzeugen, das eine Frage benötigt. *Wo:* Kapitel 12 und 25.


### Wartung und Asset-Management

**Wartungsmanagement.** Präventive Arbeit planen, Anfragen stellen und Eingriffe aufzeichnen. *Wo:* Kapitel 14 und 20.

**Maschinenzustandsüberwachung.** Stopps und ihre Auswirkungen in Echtzeit erkennen. *Wo:* Kapitel 10 und 20.

**Prädiktive und präskriptive Wartung.** Einen Ausfall vorhersagen und die korrigierende Aktion benennen. *Wo:* Kapitel 20.


### Künstliche Intelligenz, Maschinelles Lernen und agentische KI

**KI- und Maschinellen-Lern-Integration.** Konfiguration automatisieren, Prozesse optimieren und analysieren, was als Nächstes kommt. *Wo:* Kapitel 8 und 22.

**Autonome KI-Agenten.** Ein Ziel akzeptieren, es zerlegen, Werkzeuge wählen, handeln und den Plan anpassen. *Wo:* Kapitel 5 und 10.

**Agent-Studio und Multi-Agent-Orchestrierung.** Vorgefertigte oder benutzerdefinierte Agenten über komplexe Workflows verteilen. *Wo:* Kapitel 10 und 27.

**LLM-gestützte Konfiguration.** Arbeitsanweisungen und Konfiguration aus bestehenden Dokumenten erzeugen. *Wo:* Kapitel 8 und 29.


**Model Context Protocol als KI-Governance.** Verantwortungsgrenzen, menschliche Aufsicht und Auditierbarkeit definieren. *Wo:* Kapitel 27.

**KI-Observability und Transparenz.** Die Quellen einer Entscheidung und ihre Vertrauensspanne zurückverfolgen. *Wo:* Kapitel 27.


### Digitaler Zwilling und Simulation

**Digitaler Zwilling als zentraler Daten-Hub.** Ein lebendiges Modell des Prozesses für kontinuierliche Analyse und Optimierung. *Wo:* Kapitel 24.

**What-if-Simulation.** Alternativen Szenarien, Produktmixe und simulierte Ausfälle testen. *Wo:* Kapitel 24.

**Golden-Batch-Replikation.** Die Bedingungen einer optimalen Charge finden und reproduzieren. *Wo:* Kapitel 24.

**Immersives Training.** Digitaler-Zwilling-Umgebungen in AR und VR für komplexe Verfahren. *Wo:* Kapitel 26.


### IIoT, Edge Computing und fortschrittliche Konnektivität

**Edge-Verarbeitung für ultra-niedrige Latenz.** Modelle und Steuerungslogik an der Maschine ausführen, nicht in der Cloud. *Wo:* Kapitel 7 und 9.

**Unified Namespace und Streaming.** Eine kohärente, Echtzeit-Datenschicht zwischen OT und IT, mit einer Verbindung zum Broker. *Wo:* Kapitel 9.

**5G und fortschrittliche industrielle Netzwerke.** Privates 5G, OPC UA und MQTT als Transport der Fabrik. *Wo:* Kapitel 9.

**Semantischer Kontext und Wissensgraph.** Daten nach Beziehung organisieren, nicht nur nach der ISA-95-Hierarchie. *Wo:* Kapitel 9 und 25.


**Cloud-native und containerisierte Architektur.** Bereitstellung auf Kubernetes, hohe Verfügbarkeit, vereinfachte Updates. *Wo:* Kapitel 7.

**Hybride Edge-Cloud-Bereitstellung.** Kritische Funktionen on-premises, Analytik in der Cloud. *Wo:* Kapitel 7.


### Erweiterte Realität, XR und Bedienerunterstützung

**Schritt-für-Schritt-AR-Arbeitsanweisungen.** Visuelle Anweisungen, die auf die Maschine überlagert werden, mit beiden Händen frei. *Wo:* Kapitel 26.

**Materialnavigation und Lokalisierung.** Den Bediener zur exakten Position einer Komponente führen. *Wo:* Kapitel 26.

**AR-Prozessdatenvisualisierung.** Live-Daten auf die Ausrüstung oder das Teil überlagern. *Wo:* Kapitel 26.

**Immersives XR-Training.** Training zu komplexen Verfahren und Notfallszenarien in erweiterter Realität. *Wo:* Kapitel 26.


### Softwarearchitektur, Komposibilität und Low-Code

**Cloud- und SaaS-Architekturen.** Skalierbarkeit, Fernzugriff und niedrigere Startkosten. *Wo:* Kapitel 7.

**Modularität und Komposibilität.** Nur die benötigten Funktionen implementieren und sie in das bestehende Ökosystem integrieren. *Wo:* Kapitel 8.

**Komposibilität und Microservices.** Unabhängige Dienste über offene APIs zusammenstellen und neu konfigurieren. *Wo:* Kapitel 8 und 13.

**Low-Code- und No-Code-Erweiterbarkeit.** Geschäftsanwendern erlauben, Schnittstellen, Flows und Logik zu ändern. *Wo:* Kapitel 21 und 29.


**Multi-Site-Unterstützung und Zentralisierung.** Prozesse und Stammdaten über mehrere Werke hinweg verwalten. *Wo:* Kapitel 20 und 21.


### Sicherheit und Governance

**Security by Design.** Architektonische Sicherheit, Domänensegmentierung und DevSecOps. *Wo:* Kapitel 7 und 27.

**Mutual TLS.** Gegenseitige Authentifizierung zwischen Diensten. *Wo:* Kapitel 7.

**Cyber-Hardening und Zertifizierung.** Konformität mit IEC 62443-4-1 und vereinfachte Updates. *Wo:* Kapitel 7 und 27.

**KI-Governance und menschliche Aufsicht.** Guardrails, Auditierbarkeit und eine Spur jeder Entscheidung. *Wo:* Kapitel 27.


### Nachhaltigkeit und menschenzentrierte Produktion

**Kohlenstoff- und Energiemonitoring.** Verbrauch und Emissionen pro Prozess oder pro Produkt. *Wo:* Kapitel 23.

**Kontextbewusste Energieoptimierung.** Energieintensität nach Charge, Einheit oder Schicht analysieren und darauf reagieren. *Wo:* Kapitel 23.

**Optimierung basierend auf menschlichen Metriken.** Empfehlungen, die Wohlbefinden und kognitive Last berücksichtigen. *Wo:* Kapitel 23 und 26.

**Menschlicher digitaler Zwilling mit kognitiven Daten.** Neuroergonomische Planung aus einem Modell der Last der Person. *Wo:* Kapitel 26.


**Reduktion der kognitiven Last durch kontextuelle Schnittstellen.** Weniger anzeigen, zum richtigen Moment, in der richtigen Form. *Wo:* Kapitel 26.

**Inklusive und adaptive Schnittstellen.** HMI, die Unterschiede in Alter, Fähigkeit und Neurotyp berücksichtigt. *Wo:* Kapitel 26.


## Teil II --- Fähigkeiten nach Produktionsform

### A. Wiederholende, hochvolumige Produktion

**Taktzeit und Linienausgleich.** Den Rhythmus berechnen, den die Nachfrage vorgibt, und prüfen, ob jede Station darin bleibt. *Wo:* Kapitel 14.

**OEE ausgerichtet auf Stillstand und Rüstzeit.** Verbesserung auf Stopps und Geschwindigkeitsverluste konzentrieren, nicht auf Produktvariabilität. *Wo:* Kapitel 14.

**Qualität als Prozessstabilität (in-line SPC).** Eine Drift erkennen, bevor sie im großen Stil Ausschuss produziert. *Wo:* Kapitel 14.

**Prädiktive Wartung für Linienkontinuität.** Den Ausfall antizipieren, der die gesamte Linie stoppen würde. *Wo:* Kapitel 14 und 20.


**Format- und Code-Rüstzeitmanagement.** Den Rüstvorgang schnell, codiert und frei von Einstellfehlern gestalten. *Wo:* Kapitel 14.

**Flow-Rückverfolgbarkeit statt Projekt-Rückverfolgbarkeit.** Genealogie auf Los- oder Zeitband-Ebene, ohne jedes Stück zu serialisieren. *Wo:* Kapitel 14 und 19.


### B. Prozess- und Chargenproduktion

**Rezept und Master Batch Record.** Die zugelassene Spezifikation: Materialien, Ausrüstung, Parameter, Probenahme, Anweisungen. *Wo:* Kapitel 15.

**Electronic Batch Record.** Eine kontinuierliche, digital signierte Aufzeichnung jedes Ereignisses im Chargenleben. *Wo:* Kapitel 15.

**Nichtkonformität und automatische Hold.** Eine Charge blockieren, sobald ein Parameter seinen validierten Bereich verlässt. *Wo:* Kapitel 15.

**Los- und kritische Komponenten-Rückverfolgbarkeit.** Rohmaterial-Lose, Prozessparameter und Fertigprodukteigenschaften verknüpfen. *Wo:* Kapitel 15.


**Feste Kapazität und Werksengpässe.** Chargen innerhalb der tatsächlichen Verfügbarkeit von Reaktoren und Linien planen. *Wo:* Kapitel 15.

**LIMS und Laboreinbindung.** Analytische Ergebnisse in die Chargenaufnahme übernehmen, rückverfolgbar. *Wo:* Kapitel 15.


### C. Projektbasierte und engineer-to-order-Produktion

**One-order-one-BOM.** Eine Stückliste, die spezifisch für den Auftrag ist und mit dem Projekt überarbeitet wird. *Wo:* Kapitel 16.

**Projektlebenszyklus nach Phase, Baugruppe und Operation.** Fortschritt nach Engineering, Fertigung, Montage und Test verfolgen. *Wo:* Kapitel 16.

**Engineering Change Management in Echtzeit.** Eine Designänderung sofort operativ machen, mit Dokument-zu-Teil-Rückverfolgbarkeit. *Wo:* Kapitel 16.

**Endkapazitätsplanung und Projektkonflikte.** Knappe Ressourcen nach Priorität, Frist, Abhängigkeit und Risiko zuweisen. *Wo:* Kapitel 16.


**Echtzeit-Projektkostenkontrolle.** Materialien, Arbeit, Unterauftrag und Energie dem Projekt zuordnen und die Drift früh erkennen. *Wo:* Kapitel 16.

**Technische Dokumentation als Single Source of Truth.** Zeichnungen, Spezifikationen und Testverfahren mit der im Bau befindlichen Einheit verknüpfen. *Wo:* Kapitel 16.

**Critical Chain Management.** Kritische Termine unter struktureller Unsicherheit schützen, anstatt den Linienrhythmus zu optimieren. *Wo:* Kapitel 16.

**Native Einheitsserialisierung.** Jede Maschine oder Anlage ist eine serialisierte Entität mit einer vollständigen Historie. *Wo:* Kapitel 16.


### D. Job-Shop und High-Mix, Low-Volume-Produktion

**Variabilität pro Job und pro Ressource.** Leistung unterschieden nach Job, nach Maschine und nach der Kombination. *Wo:* Kapitel 17.

**Detaillierte Routenführung und häufige Rüstungen.** Komplexe Sequenzen, externe Operationen, strukturierte Rüst- und Werkzeugwechsel. *Wo:* Kapitel 17.

**Endkapazitätsplanung unter Fragmentierung.** Verschiedene Jobs auf gemeinsamen Ressourcen unter Vorrang-, Werkzeug- und Rüstbeschränkungen zuweisen. *Wo:* Kapitel 17.

**Job- und Serienrückverfolgbarkeit.** Die Geschichte jedes Stücks oder Jobs rekonstruieren, einschließlich ausgelagerter Operationen. *Wo:* Kapitel 17.


**Dokumentation pro Code.** Die richtige Zeichnung, das richtige NC-Programm und die richtige Anweisung an jede Operation liefern. *Wo:* Kapitel 17.

**Sichtbarkeit auf fragmentiertem WIP.** Sehen, wo sich jeder Job in einem Fluss befindet, der keine Linie ist. *Wo:* Kapitel 17.


### E. Assemble-to-order und konfigurierte Produktion

**Konfiguration in Arbeitsanweisungen übersetzen.** ERP-Optionen in variantenspezifische Anweisungen, Rüstungen und Sequenzen umwandeln. *Wo:* Kapitel 18.

**Serialisierte Komponenten und Komponenten-Genealogie.** Die kritische Komponente zurückverfolgen, nicht nur das Los, für Konformität und Rückrufe. *Wo:* Kapitel 18.

**Häufige Engineering-Änderungen und kurze Lebenszyklen.** Neue Revisionen schnell aufnehmen und die Einführung neuer Produkte verkürzen. *Wo:* Kapitel 18.

**Mixed-Modell-Linienausgleich.** Verschiedene Varianten in Sequenz ausführen, ohne den Rhythmus zu verlieren. *Wo:* Kapitel 18.


**Variantenlevel-Qualitätskontrolle.** Die Toleranzen und Annahmeregeln anwenden, die zu dieser Konfiguration gehören. *Wo:* Kapitel 18.


### F. Das MES als Maßanzug

**Kein universelles MES.** Dieselben Fähigkeiten haben in verschiedenen Produktionsformen unterschiedliches Gewicht. *Wo:* Kapitel 8.

**Auswahl nach Produktionsform.** Hochvolumen will Stabilität, Takt und in-line SPC; Projektarbeit will BOM-by-order, Kosten- und Änderungssteuerung. *Wo:* Kapitel 14 bis 18.

**Ein Portfolio, keine Checkliste.** Fähigkeiten auswählen und gewichten, anstatt den gesamten Katalog zu kaufen. *Wo:* Kapitel 8 und 29.


## Was die Map zeigt

Lesen Sie die dritte Spalte hinunter, und ein Muster erscheint. Die Fähigkeiten sind nicht gleichmäßig verteilt. Eine kleine Anzahl von Kapiteln --- 8, 9, 10, 13, 25 und 27 --- trägt die Architektur, weil die Architektur ist, wo die Fähigkeiten ermöglicht werden. Die zehn Fabriken tragen den Rest, weil eine Fähigkeit erst dann real ist, wenn ein Werk sie in einer schlechten Nacht nutzt.

Die Map zeigt auch, was die Liste nicht zeigen kann: Keine dieser Fähigkeiten entscheidet allein über irgendetwas. Ein Zeitplan ist ein Vorschlag. Eine Rückverfolgbarkeit ist eine Erinnerung. Ein OEE ist eine Punktzahl. Die Entscheidung ist der Akt, der sie in Produktion verwandelt, und der Akt ist es, worum es in diesem Buch geht.

Die zwei architektonischen Einträge, die die erste Ausgabe implizit ließ, werden nun in eigenen Abschnitten behandelt: *Agent-Studio und Multi-Agent-Orchestrierung* in **One Agent or Several** (Kapitel 10), und *Komposibilität und Microservices* in **The Parts That Can Be Replaced** (Kapitel 13). Der Index verweist dorthin, weil der Unterschied zwischen einem Agenten und mehreren, und zwischen einem Plugin und einem Dienst, architektonisch ist, nicht kosmetisch.
