# Kapitel 15 --- Die Charge, die nicht rückgängig gemacht werden kann

Der Reaktorsaal bei Aurelia Farmaceutici ist um 2:40 Uhr an einem Donnerstagmorgen wie ein Operationssaal ausgeleuchtet und riecht nach gar nichts, was der Sinn der Sache ist.

Der Saal hat vier Reaktoren, und sie sind nicht schön. R-3 ist ein glasauskleidetes Gefäß, vier Meter hoch, mit einem Mantel drumherum, einer Personenschleuse oben, einem Ventilcluster an seiner Basis und einem kleinen Panel auf einem Sockel daneben, das die Chargennummer, die Manteltemperatur, die Produkttemperatur, die Rührwerksgeschwindigkeit und eine Streifenfolge von Trendlinien anzeigt, die von rechts nach links scrollen wie der Monitor eines Patienten. Der Boden ist epoxidbeschichtet, die Wände sind bis zu einer Höhe von zwei Metern abwischbar, und das Licht ist weiß und gleichmäßig und wirft keinen Schatten. Der Raum wird bei niedrigerem Druck gehalten als der Korridor, sodass die Luft nach innen strömt und nichts ihn verlässt. Es riecht nach nichts, weil das Gefäß geschlossen ist und die Luft gereinigt wird, und die Geruchlosigkeit ist das Teuerste im Gebäude.

Ilaria Conti ist heute Nacht die Bedienerin von R-3. Sie ist seit neun Jahren bei Aurelia und seit sechs Jahren an Reaktoren tätig, und sie arbeitet so, wie erfahrene Bediener arbeiten, was bedeutet, dass sie den Trend mehr liest als die Zahl. Um 02:29 hebt der Trend, der vierzig Minuten lang bei 61,4 flach war, den Kopf, und das Panel gibt einen Zweiton-Alarm von sich, den jeder im Gebäude durch eine geschlossene Tür hören kann und den niemand mag. Sie schaut auf die Zahl: 62,1 Grad. Die Obergrenze im Master-Batch-Record beträgt 62,0.

Die Charge ist AB-2417, 2.400 Kilogramm eines Zwischenprodukts, das zu einem Injektionsmittel werden soll, und sie ist allein an Materialien 380.000 Euro wert, bevor jemand die Reaktorzeit oder die vier Wochen Planung zählt, die sie dorthin gebracht haben. Der validierte Bereich für den Schritt liegt bei 58 bis 62 Grad, festgelegt durch drei Validierungsläufe im Jahr 2021 und in einer Tabelle mit einem Rahmen im Master-Batch-Record eingetragen.

Conti tut, was das Verfahren vorsieht. Sie nimmt das Telefon auf dem Sockel ab und ruft den Schichtleiter an, der Tomasi heißt und sich im Versorgungsgebäude zweihundert Meter entfernt aufhält, weil die Kühlwasserschleife die ganze Woche über Geräusche gemacht hat und Tomasi dort geschlafen hat, um darauf zu hören. Das Telefon klingelt sechs Mal und geht ins Leere. Sie ruft erneut an, und um 02:40, beim sechsten Klingeln des zweiten Anrufs, geht er ran.

„R-3, acht Zehntel über, elf Minuten“, sagt sie.

„Halten Sie es. Ich komme.“

„Es ist bereits gehalten“, sagt sie, und dann sieht sie sich zum ersten Mal seit 02:29 das Panel richtig an und sieht, dass es wahr ist, und dass sie nichts angefasst hat.

## Das Rezept und die Aufzeichnung

Eine Chargenanlage stellt keine Dinge her. Sie stellt Mengen her.

Die Unterscheidung klingt philosophisch und ist völlig praktisch. In einer Glasfabrik kann ein schlechtes Glas vom Förderband genommen und in einen Container geworfen werden, und die Linie läuft weiter. In einem Reaktor ist das Produkt 2.400 Kilogramm Flüssigkeit in einem Gefäß, und es ist alles ein Ding. Man kann es nicht sortieren. Man kann den Teil herauspicken, der zu heiß war. Wenn das Material falsch ist, ist das Material falsch, und die einzigen verbleibenden Fragen sind, ob es durch einen Rückschritt einen Schritt korrigiert werden kann, oder ob es zerstört werden muss, und beide Fragen kosten Geld in Mengen, die groß genug sind, um eine Sitzung darüber abzuhalten.

Das Dokument, das die Charge regelt, ist der Master-Batch-Record: das Rezept, geschrieben als eine Reihe von Anweisungen und eine Reihe kritischer Parameter, mit den Bereichen, innerhalb derer jeder Parameter bleiben muss, die Materialien und ihre Mengen, die Ausrüstung, die Probenahmestellen und die Tests. Für jede Charge wird das Master in eine ausgeführte Aufzeichnung kopiert, und die ausgeführte Aufzeichnung wird im Verlauf der Chargenbearbeitung ausgefüllt: wer was wann hinzugefügt hat, bei welcher Temperatur, mit welchem Ergebnis. In einer Papieranlage ist diese Aufzeichnung ein Ordner, der der Charge durch das Gebäude folgt und bei jedem Schritt unterschrieben wird. In einer Anlage wie Aurelia ist sie elektronisch, und die elektronische Version hat drei Eigenschaften, die die Papierversion nie hatte. Sie ist zeitgleich, weil die Werte von den Instrumenten kommen und nicht von einem Stift. Sie ist vollständig, weil nichts leer gelassen werden kann. Und sie ist unveränderlich, weil ein Eintrag, einmal unterschrieben, nur durch einen weiteren Eintrag geändert werden kann, der besagt, was geändert wurde und warum, mit einem Namen und einem Zeitstempel versehen.

Diese letzte Eigenschaft ist das Ganze von 21 CFR Part 11, der amerikanischen Verordnung von 1997, die besagt, was ein elektronischer Datensatz sein muss, wenn er an die Stelle eines unterschriebenen Papiers treten soll. Die Regel geht nicht um Software. Sie geht um den Gerichtssaal: ein Prüfer, ein Inspektor oder der Anwalt eines Klägers muss in der Lage sein, sich den Datensatz anzusehen und nicht nur zu sehen, was passiert ist, sondern wer gesagt hat, dass es passiert ist, wann, und ob seitdem jemand daran herumgefummelt hat. Ein Datensatz, der stillschweigend bearbeitet werden kann, ist kein Datensatz. Er ist ein Entwurf.

![Diagramm](../../assets/diagrams/d15-batch-states.DE.svg)

Das Diagramm des Lebens einer Charge ist kurz und unerbittlich. Eine Charge ist in Bearbeitung, und dann ist sie entweder abgeschlossen oder gehalten. Ein Halt ist keine Pause; es ist ein Zustandswechsel, der das Material aus dem Fluss herausnimmt und irgendwohin bringt, wo der Prozess es nicht erreichen kann. Von Halt geht es in Quarantäne, was gleichzeitig ein physischer Ort und ein Status ist, und von Quarantäne geht es zur Überprüfung, wo eine Person mit einem Titel entscheidet, ob es freigegeben oder abgelehnt wird. Freigabe schickt es weiter in den nächsten Schritt. Ablehnung schickt es zur Vernichtung, mit einem Zeugen und einem Zertifikat, weil eine Pharmafabrik nichts leise wegwirft.

Zwischen in Bearbeitung und abgeschlossen gibt es keinen Zweig, der *wahrscheinlich in Ordnung* sagt. Das ist das Design, und es ist der Grund, warum die Industrie langsam ist, und es ist der Grund, warum der Industrie vertraut wird.

## Elf Minuten

Was auf dem Bildschirm passierte, während Conti wählte, dauerte neunzig Sekunden und brachte vier Dinge hervor.

Das erste war der Halt. Um 02:29:14 änderte sich der Chargenstatus von in Bearbeitung zu Halt, und das Entladeventil an der Basis von R-3 wurde auf der Steuerungsebene gesperrt, was bedeutete, dass selbst ein manueller Befehl vom Panel abgelehnt worden wäre. Der Sollwert des Mantels ging gleichzeitig um drei Grad herunter. Die Sperre ist der Teil, der zählt. Ein Status auf einem Bildschirm ist ein Etikett; ein gesperrtes Ventil ist eine Tatsache.

Das zweite war der Assay. Das Laborinformationsmanagementsystem der Anlage enthält die Ergebnisse jeder Probe, und es gab eine In-Prozess-Probe von AB-2417, die um 01:50 genommen wurde, vor dem Exkurs, die mit 98,9 Prozent Reinheit und Verunreinigungen von 0,11 Prozent zurückgekommen war. Dieses Ergebnis war kein Beweis dafür, dass die Charge gut war, weil es den elf Minuten vorausging. Aber es war eine starke Vorannahme, und es änderte die Frage von *ist dieses Material zerstört* zu *wie viel haben uns elf Minuten bei acht Zehntelgrad gekostet*.

Das dritte war die Genealogie. Zwei Upstream-Lose speisten AB-2417: der Wirkstoff-Lot API-3391 und das Lösungsmittel-Lot SOL-7720. Beide waren freigegeben, beide hatten Zertifikate, und beide waren nun in eine Untersuchung verwickelt, die im schlimmsten Fall auf jede Charge ausgedehnt werden müsste, die dieselben beiden Lose verwendet hatte. Der Agent stellte diese Liste in weniger als einer Minute zusammen, was die Art von Sache ist, die eine Qualitätsabteilung drei Tage dauert, wenn die Links in drei Tabellenkalkulationen leben und eine davon auf jemandes Laptop ist.

Das vierte war die Abweichung. Eine Abweichung ist der formale Datensatz einer Abweichung vom Master-Batch-Record, und sie hat eine Nummer, eine Beschreibung, eine Ursachenanalyse, eine Produktauswirkungsbewertung und eine Disposition. Um 02:30:40 öffnete der Agent DEV-1187 und schrieb die ersten vier Abschnitte aus den Daten, die er hatte: was passiert ist, wann, wie lange, gegen welches Limit, mit welchen Materialien, mit welchem Assay. Er ließ die Ursachenanalyse und die Disposition leer, weil das Urteile sind, und er ließ die Freigabezeile leer, weil das eine Unterschrift ist.

Dann, um 03:20, ruft er Marco Rinaldi an. Er wartet bis halb vier, weil die Charge gehalten und gesperrt ist, das Labor vor sechs nicht öffnet und ein Anruf um halb drei nichts kaufen würde außer einem Mann, der im Dunkeln wach ist.

Rinaldi ist der Qualitätsicherungsmanager, und er macht das seit sechsundzwanzig Jahren, und er geht um 03:20 in seiner Küche mit ausgeschaltetem Licht ans Telefon, weil er gelernt hat, diese Anrufe stehend entgegenzunehmen und das Licht nicht einzuschalten, bis er weiß, wie schlimm es ist.

„Rinaldi.“

„Guten Morgen. Charge AB-2417 auf R-3, Temperaturausschlag. Acht Zehntel Grad über der Obergrenze für elf Minuten, von 02:29 bis 02:40. Die Charge ist gehalten und das Ventil ist gesperrt. Der In-Prozess-Assay um 01:50 war neunundneunzig Komma neun. Die beiden Upstream-Lose sind API-3391 und SOL-7720, beide freigegeben. Die Abweichung ist offen als DEV-1187.“

„Wer weiß sonst noch etwas?“

„Tomasi ist auf dem Weg in den Saal. Der Werksleiter wurde nicht angerufen. Die Charge ist nicht im Trockner, und sie wird es nicht sein.“

Rinaldi steht einen Moment in der dunklen Küche. Die Unterscheidung, die der Agent gerade getroffen hat – die Charge ist nicht im Trockner, und sie wird es nicht sein – ist der Unterschied zwischen einem Ereignis und einer Katastrophe, und er hört ihn.

„Was willst du von mir?“

„Eine Entscheidung um Viertel nach acht. Das validierte Verfahren erlaubt eine Nachbearbeitung über Route RP-4, die das Material zurück zum Kristallisationsschritt bringt. Die Alternative ist die Vernichtung. Ich habe die Auswirkungenbewertung entworfen und brauche deine Unterschrift, nicht deine Meinung um drei Uhr morgens.“

„Viertel nach acht“, sagt Rinaldi, und legt auf, und geht nicht wieder ins Bett.

## Was der Batch-Record gesagt hätte

Ein traditionelles MES hätte den Ausschlag protokolliert, und es hätte ihn gut protokolliert.

Um 02:29 hätte es die Temperatur in den Historiker geschrieben, das Limit markiert und einen Alarm ausgelöst. Um 02:29:30 hätte es einen Nichtkonformitätsdatensatz mit der Chargennummer und dem Parameter erstellt. Und dann, um 02:30, hätte es ein Abweichungsformular ausgedruckt – drei Seiten, im Format der Anlage, mit der ausgefüllten Chargennummer und dem Rest leer – und es hätte die Charge genau dort gelassen, wo sie war: in Bearbeitung.

Das ist der entscheidende Ausdruck. In Bearbeitung ist keine Entscheidung; es ist das Fehlen einer. Das Material bleibt im Gefäß, das Gefäß bleibt besetzt, und die Charge behält ihren Platz im Fluss, während ein Mensch entscheidet, was sie ist. In einer Anlage mit vier Reaktoren und einer Kampagne, die auf den Tag genau geplant ist, ist eine Charge, die in Bearbeitung sitzt, ein Reaktor, der nicht genutzt werden kann, was eine nachfolgende Charge ist, die nicht starten kann, was ein Kundendatum ist, das verschiebt. Nicht nur die Charge ist auf Halte. Die Anlage ist es auch.

Also hätte die Charge gesessen. Conti hätte ihre Schicht um sechs beendet und eine Übergabenotiz geschrieben. Tomasi wäre gekommen, hätte sich den Trend angesehen, die Qualitätsabteilung angerufen und eine Nachricht hinterlassen. Jemand von der QA wäre um acht gekommen, hätte das Papier gelesen, das Labor nach dem Assay angerufen, festgestellt, dass der Assay vor dem Ausschlag war und einen weiteren verlangt, und der zweite Assay wäre um neun genommen und um elf ausgewertet worden. Die Abweichung wäre am Nachmittag von Hand geschrieben worden, aus dem Gedächtnis, von einer Person, die elf Minuten aus einer Trendlinie und einer Schichtnotiz rekonstruiert. Die nachfolgende Charge, die für denselben Reaktor um zwölf geplant war, wäre auf den nächsten Tag verschoben worden, und die Kampagne wäre um einen Tag gerutscht, und der Kunde wäre am Freitag informiert worden.

Nichts davon ist Nachlässigkeit. Jeder Schritt ist das, was eine sorgfältige Organisation tut, wenn sie eine Aufzeichnung und keine Hände hat. Das MES hätte den Ausschlag perfekt aufgezeichnet, und die Aufzeichnung wäre genau das gewesen, was der Prüfer sehen wollte, und sie wäre von einer Anlage geschrieben worden, die bereits sechs Stunden und einen Tag der Kampagne verloren hatte.

Hier ist das Protokoll, wie es um Viertel nach acht stand.

```
02:29:07  R-3 Produkt 62,1 C, Limit 62,0; Steigung +0,07 C pro Min
02:29:14  AB-2417 auf HOLD; Entladeventil gesperrt; Mantel-Sollwert -3 C
02:29:31  LIMS Assay 01:50 98,9 Prozent; Verunreinigungen 0,11 Prozent
02:30:02  Genealogie: API-3391 und SOL-7720, beide freigegeben; Vorwärtsliste erstellt
02:30:40  DEV-1187 geöffnet; Auswirkungenbewertung entworfen; Ursache offen gelassen
02:40:12  Spitze 62,8 C, Wendepunkt; 11 Min über Limit; kein nachfolgender Start
03:20:05  Anruf an QA Rinaldi, 4 Min 10 s; Entscheidung für 07:15 festgelegt
```

Sieben Zeilen, und sechs davon wurden geschrieben, bevor ein Mensch mit dem Wählen fertig war. Die siebte ist der Anruf, und die Zustimmung, die ihm um 07:15 folgte, ist überhaupt nicht im Protokoll, weil das Protokoll aufzeichnet, was der Agent getan hat, und die Unterschrift ist das, was der Mann getan hat.

Der Einwand ist der, den jeder Qualitätsmanager erhebt, und er ist der richtige Einwand. Ein System, das eine Charge hält, ist ein System, das entschieden hat, dass die Charge verdächtig ist, und wenn es falsch liegt, hat es eine 380.000-Euro-Charge wegen eines Fehlalarms gestoppt, und in einer Anlage mit vier Reaktoren ist ein Fehlalarm nicht kostenlos. Was, wenn das Thermoelement driftet? Was, wenn der Ausschlag ein Instrumentenartefakt ist und der Agent gerade eine perfekt gute Charge in Quarantäne gesteckt und dem Unternehmen einen Tag gekostet hat?

Die Antwort steht in der zweiten und dritten Zeile. Der Halt ist reversibel, und er wird von einer Person mit einer Unterschrift rückgängig gemacht, und der Assay sagt der Person, ob sie ihn rückgängig machen soll. Die Asymmetrie ist das Argument: Ein Halt, der nicht hätte passieren sollen, kostet Stunden, und eine Charge, die gehalten hätte werden sollen und nicht gehalten wurde, kostet einen Rückruf. Eine Anlage, die in die Richtung der Vorsicht falsch liegt, verliert Zeit. Eine Anlage, die in die andere Richtung falsch liegt, verliert das Unternehmen. Jedes System, das unter Unsicherheit entscheidet, muss so gebaut sein, dass es in die günstige Richtung fehlschlägt, und das ist ein Satz, der in den Umschlag gehört, nicht in den Code.

Der Agent wusste nicht, was das Molekül war. Er kannte ein Limit, eine Dauer, einen Assay, zwei Losnummern und eine validierte Route namens RP-4, und er handelte innerhalb eines schriftlichen Rahmens: Er darf eine Charge halten und ein Ventil sperren, ohne zu fragen, weil ein Halt reversibel ist; er darf keine Charge freigeben, keine Abweichung unterzeichnen oder eine Nachbearbeitung autorisieren, weil diese irreversibel sind oder jemandes Name sind. Zwischen den beiden darf er entwerfen. Entwerfen ist die Arbeit, die die sechs Stunden verbraucht, und Entwerfen ist der Teil, der keine Unterschrift trägt.

## Die Arithmetik eines Halts

Ein Halt kostet Geld in zwei Währungen, und die Anlage spürt die zweite mehr.

Die erste ist die Belegung. Ein Reaktor bei Aurelia kostet etwa 9.000 Euro pro Stunde, um besetzt zu bleiben, wenn man die Versorgungsmedien, die Arbeit, die Laborzeit, die Abschreibung und den verdrängten Zeitplan zählt. Der Halt auf AB-2417 dauerte vier Stunden und sechsundvierzig Minuten, von 02:29 bis 07:15, was 42.900 Euro sind. Der traditionelle Weg, sechs Stunden und ein Tag der Kampagne, ist mehr als 54.000 Euro, bevor man die nachfolgende Charge zählt, die verschoben wurde.

Die zweite Währung ist die Charge selbst. Die Nachbearbeitung von 2.400 Kilogramm über Route RP-4 kostet 22.000 Euro, hauptsächlich in Lösungsmittel, Energie und den zweiten Durchgang durch die Kristallisation. Die Vernichtung der Charge kostet 380.000 Euro, was das Material ist, und die Reaktorzeit, und die vier Wochen Planung, und die Kundenallokation, die neu verhandelt werden muss. Die Lücke zwischen diesen beiden Zahlen beträgt 358.000 Euro, und das ist der Grund, warum das validierte Verfahren existiert: Jemand hat vor Jahren die Studien durchgeführt, die bewiesen haben, dass das Material einen Schritt zurückgehen und richtig herauskommen kann, und hat die Route aufgeschrieben, und die Route ist jetzt ein Dokument, das eine Anlage um drei Uhr morgens nutzen kann.

Und dann gibt es die Zahl, die den Halt billig macht. Wenn AB-2417 weitergegangen wäre, und in den Trockner, und in Fläschchen, und in eine Sendung, und wenn der Ausschlag bei der nächsten Prüfung statt um 02:40 entdeckt worden wäre, hätte der Rückruf des Fertigprodukts über 4 Millionen Euro betragen. Nicht die Charge: das Produkt, das aus der Charge hergestellt wurde, in jedem Lager und jeder Krankenhausapotheke, das es erhalten hat, plus die Untersuchung, plus die Mitteilung an die Aufsichtsbehörde, plus der Satz im nächsten Prüfungsbericht, der besagt, dass die eigenen Aufzeichnungen des Unternehmens einen Ausschlag zeigten, auf den es nicht reagiert hat.

Vier Millionen gegen dreiundvierzigtausend. Das ist die gesamte Arithmetik dieses Kapitels, und sie ist nicht knapp.

## Die Erinnerung an eine Katastrophe

Der Batch-Record ist ein langweiliges Dokument, und er ist absichtlich langweilig, und der Grund ist eine Flasche Elixier, die 1937 in den Vereinigten Staaten verkauft wurde.

Das Elixier war Sulfanilamid, ein Arzneimittel, das in Tabletten und Pulver erhältlich war, gelöst in Diethylenglykol, damit es als angenehme Flüssigkeit für Kinder verkauft werden konnte. Diethylenglykol ist ein Lösungsmittel, und es ist auch ein Gift, und die Firma, die das Elixier herstellte, ein kleines Unternehmen in Tennessee, testete es auf Geschmack, Aussehen und Duft. Es testete es nicht auf Toxizität, weil das Gesetz es 1937 nicht erforderte. Als die Flaschen zurückgerufen wurden, waren 107 Menschen gestorben, viele von ihnen Kinder, und die öffentliche Reaktion führte zum Federal Food, Drug, and Cosmetic Act von 1938, der verlangte, dass ein Hersteller ein Arzneimittel vor dem Verkauf als sicher nachweist, und der Inspektoren das Recht gab, in eine Fabrik zu gehen und die Aufzeichnungen einzusehen.

Vierundzwanzig Jahre später wurde die Lektion ein zweites Mal gelehrt, in einer anderen Tonart. Thalidomid war in Europa seit Ende der 1950er Jahre als Beruhigungsmittel und als Mittel gegen Morgenübelkeit verkauft worden, und es verursachte schwere Missbildungen bei Tausenden von Kindern. Die Vereinigten Staaten blieben das Schlimmste weitgehend erspart, hauptsächlich weil eine medizinische Beamtin der Food and Drug Administration, Frances Kelsey, den Hersteller immer wieder um weitere Daten bat und die Anwendung nicht genehmigen wollte. 1961 wurde das Arzneimittel in Deutschland zurückgezogen, und 1962 verabschiedete der amerikanische Kongress den Kefauver-Harris Amendment, der den Nachweis von Wirksamkeit sowie Sicherheit erforderte und die informierte Einwilligung von Patienten in klinischen Studien.

Regulierung ist in dieser Industrie die Erinnerung an eine Katastrophe. Der Master-Batch-Record, die Abweichung, der Halt, die Unterschrift mit einem Namen und einem Zeitstempel, die Regel, dass ein Datensatz nicht ohne eine Spur der Änderung bearbeitet werden kann: Nichts davon existiert, weil jemand in einem Ausschuss Dokumentation mochte. Sie existieren, weil hundertundsieben Menschen an einem Lösungsmittel gestorben sind, das gut schmeckte, und weil ein Beruhigungsmittel, das jeden Test bestand, den seine Zeit kannte, Kinder beschädigte, die noch nicht geboren waren, als es genehmigt wurde.

Die Anlage in Latina läuft auf dieser Erinnerung. Der validierte Bereich von 58 bis 62 Grad ist keine Präferenz; er ist der Rückstand von Studien, die festgestellt haben, wo das Molekül stabil ist und wo es zu degradieren beginnt, und das Band ist schmal, weil die Studien ehrlich über die Grenzen waren. Die elf Minuten sind wichtig, weil die Aufzeichnung von ihnen alle überleben wird, die im Gebäude sind, und weil die Frage, die ein Inspektor stellt, nicht *hast du einen Ausschlag gehabt* ist – jede Anlage hat Ausschläge – sondern *was hast du getan, als du einen hattest, und wer hat entschieden, und wo ist das Papier*.

Um 07:15 saß Rinaldi an seinem Schreibtisch mit dem Entwurf auf dem Bildschirm. Er las die Auswirkungenbewertung zweimal, änderte einen Satz über das Probenintervall und unterschrieb. Die Unterschrift ist eine elektronische, mit einem Namen, einer Rolle, einem Zeitstempel und einem Hash, und sie ist das Einzige in der ganzen Nacht, was das Gesetz als eine Entscheidung betrachtet. Alles davor war Vorbereitung. Der Agent hatte die Vorbereitung in vier Stunden und sechsundvierzig Minuten erledigt, die meiste davon in den ersten neunzig Sekunden, und der Mann hatte die Entscheidung in elf Minuten getroffen, was die richtige Arbeitsteilung ist und die, die die Industrie seit dreißig Jahren zu erreichen versucht, ohne es jemals ganz auszusprechen.

Die Charge ging um 09:00 zurück zur Kristallisation. Die nachfolgende Charge, die für zwölf geplant war, nahm den Reaktor um neun, was bedeutete, dass die Kampagne nicht rutschte, was bedeutete, dass der Kunde in Deutschland nichts davon hörte. Die Abweichung wurde elf Tage später mit einer Ursache geschlossen, die nichts mit dem Reaktor zu tun hatte: ein verschmutztes Mantelventil, das seit dem Wartungsfenster im März langsam modulierte, und das ein Techniker fand, weil der Trend eine Schulter hatte, und weil der Agent die Schulter aufgeschrieben hatte.

Eine Charge wird in Kilogramm gemessen, und eine schlechte ist ein Gewicht, das man entweder nachbearbeitet oder zerstört. Eine Maschine wird in Monaten gemessen: ein Vertrag, ein Lieferdatum, eine Strafklausel und ein Kunde, der auf etwas wartet, das noch nie zuvor gebaut wurde.

Vierhundert Kilometer nördlich von Latina, in Bologna, baut eine Firma namens Bertolini Impianti eine Verpackungsmaschine für 9,4 Millionen Euro, und sie hat neunzig Tage Zeit dafür, und eine Gießerei in Modena wird gleich zu spät kommen.
