# Kapitel 29 --- Wie eine Fabrik zu einer agentengetriebenen Fabrik wird

Die erste Woche kostet nichts, und das ist das Wichtigste daran.

Es ist der achte Januar, zehn vor acht Uhr morgens, und zwei Ingenieure stehen auf dem Parkplatz bei Vetreria Bosco mit einem Papiernotizbuch zwischen sich. Keine Software wurde installiert. Kein Server wurde bestellt. Die private Cloud, die die Daten halten wird, existiert noch nicht, und das Werkzeug, das die Anlage auslesen wird, existiert noch nicht, und der Agent, der entscheiden wird, existiert noch nicht, und das ist kein Problem, weil die erste Woche nicht um irgendetwas davon geht.

Das Notizbuch hat vier Spalten, von Hand mit einem Lineal gezeichnet: die Uhrzeit, die Entscheidung, wer sie getroffen hat, und wie lange es gedauert hat, vom Moment, in dem die Information verfügbar war, bis zum Moment, in dem jemand handelte. Die vierte Spalte ist die, die für den größten Teil der Woche leer sein wird, weil niemand in der Anlage die Antwort kennt und niemand jemals danach gefragt wurde.

Die beiden Ingenieure sind Tommaso Rea, den dieses Buch bereits kennengelernt hat, und eine junge Frau vom Systemintegrator in Bergamo namens Federica Nava. Ihnen wurde gesagt, sie sollen die Anlage verfolgen und aufschreiben, was sie sehen, und niemandem etwas erklären, und niemandem etwas vorschlagen, und sie sollen um sechs Uhr morgens zum Schichtwechsel im Gebäude sein und um vierzehn Uhr zum Schichtwechsel und um zweiundzwanzig Uhr zum Schichtwechsel.

Bis Freitag haben sie 214 Entscheidungen.

Einundsechzig davon sind dieselbe Entscheidung, einundsechzigmal getroffen: der Scherbenanteil für die nächste Charge, der nominell 38 Prozent beträgt, den das Chargenhaus nach Augenmaß und Gewohnheit anpasst, und für den niemand jemals eine Regel geschrieben hat, weil alle es wissen. Neunzehn der 214 haben überhaupt keine Regel, nicht einmal eine Gewohnheit: Sie werden jedes Mal neu von dem getroffen, der gerade dort steht, und dieselbe Person trifft sie dienstags anders als freitags. Vierundvierzig davon werden von Personen getroffen, die nicht die Befugnis haben, sie zu treffen, und werden trotzdem getroffen, weil die Person mit der Befugnis zu Hause ist.

Und elf davon sind überhaupt keine Entscheidungen. Sie sind das Fehlen einer Entscheidung: eine Zahl, die bekannt war, eine Frage, die nie gestellt wurde, eine Handlung, von der alle annahmen, jemand anderes hätte sie ergriffen. Die Ingenieure schrieben sie in das Notizbuch mit einem Strich in der dritten Spalte, und der Strich ist der Grund, warum das Projekt genehmigt wurde.

![Diagram](../../assets/diagrams/d23-ninety-days.DE.svg)

## Die Woche, die nichts installiert

Die Studie ist der Teil der neunzig Tage, den alle überspringen wollen, und sie ist der einzige Teil, der nicht übersprungen werden kann, weil alles danach eine Konsequenz dessen ist, was sie findet.

Die Methode ist nicht kompliziert. Sie folgen der Anlage. Sie stehen eine Schicht am kalten Ende und schreiben jedes Mal auf, wenn jemand eine Wahl trifft, die verändert, was als Nächstes passiert. Sie tun es an drei Schichten, weil die Nachtschicht andere Entscheidungen trifft als die Tagschicht und der Unterschied in keinem Verfahren steht. Sie stellen für jede einzelne drei Fragen: Welche Information haben Sie benötigt, wann hatten Sie sie, und was hätte es gekostet, wenn Sie falsch gelegen hätten.

Am Ende der Woche haben Sie eine Liste, und die Liste ist das Projekt. Kein Pflichtenheft, das eine Liste dessen ist, was jemand gerne hätte, sondern ein Entscheidungsinventar, das eine Liste dessen ist, was die Anlage tatsächlich tut. Die beiden Dokumente sind nie dasselbe, und die Lücke zwischen ihnen ist der Ort, an dem die meiste Fabriksoftware seit dreißig Jahren gescheitert ist: Das Pflichtenheft beschreibt die Fabrik, die sich der Käufer vorstellt, und das Inventar beschreibt die Fabrik, die läuft.

Das Inventar bei Vetreria Bosco hatte drei Arten von Einträgen, und die drei Arten entsprechen den drei Dingen, die einem Agenten gegeben werden können.

Die erste Art ist eine Entscheidung mit einer Regel, die bereits bekannt ist und einfach nicht aufgeschrieben wurde. Der Scherbenanteil ist eine. Die Regel existiert im Kopf des Vorstehers im Chargenhaus, sie ist meistens richtig, und sie wurde nie aufgeschrieben, weil das Aufschreiben bedeuten würde, sie zu verteidigen. Diese Entscheidungen sind am günstigsten zu übertragen, weil die Anlage bereits auf die Antwort geeinigt ist; sie hat die Vereinbarung nur nie festgehalten.

Die zweite Art ist eine Entscheidung mit einer Regel, die aufgeschrieben und falsch ist. Die Rüstsequenz ist eine: Das Verfahren besagt, dass der Formensatz bereit ist, wenn er aus dem Lager kommt, und die Männer, die den Rüstvorgang durchführen, wissen, dass ein Satz, der über Nacht im Lager war, zwanzig Minuten im Aufwärmofen benötigt, bevor er verwendet werden kann, und das Verfahren hat den Ofen nie erwähnt, weil der Ofen 2011 installiert wurde und das Verfahren 2004 geschrieben wurde. Eine Regel, die aufgeschrieben und falsch ist, ist gefährlicher als eine Regel, die ungeschrieben ist, weil sie Autorität hat.

Die dritte Art ist eine Entscheidung ohne jede Regel, die von einer Person getroffen wird, gut oder schlecht, und in der das wahre Urteilsvermögen der Anlage lebt. Dies sind die letzten, die übertragen werden, und einige von ihnen sollten nie übertragen werden.

Die Woche kostet etwa 9.000 Euro, hauptsächlich in der Zeit von zwei Personen, und sie erzeugt ein Dokument von elf Seiten, das die Anlage drei Jahre lang verwenden wird. Es ist die beste Rendite im gesamten Programm und es ist der Teil, den ein Anbieter versuchen wird, auf zwei Tage Workshops zu komprimieren, weil ein Anbieter für Software bezahlt wird und die Studie keine Software ist.

## Eine Seite

Die zweite Woche erzeugt das Werkzeug, und das Werkzeug ist kleiner, als alle erwarten.

Die Daten der Anlage sind bereits da, in einem Historiker, im MES, im Instandhaltungssystem, im ERP, und die Aufgabe des Werkzeugs ist nicht, sie zu sammeln. Die Aufgabe des Werkzeugs ist es, die zwanzig oder so Dinge, die der Agent wissen muss, und die sechs Dinge, die er tun darf, offenzulegen, in der eigenen Sprache der Anlage, mit den eigenen Namen der Anlage. Die Liste der Fähigkeiten ist ein Portfolio, keine Checkliste: Die Anlage wählt die zwanzig aus, die ihre Produktionsform tragen, und lässt den Rest im Regal, und die Auswahl ist die Strategie.

Die zwanzig Dinge sind langweilig: die Zuggeschwindigkeit, die Zonentemperaturen, der Scherbenanteil der aktuellen Charge, der Artikel auf der Linie, die Stationszykluszeiten, der Rüstplan für die nächsten zwölf Stunden, die Formensätze und ihr Aufwärmzustand, die offenen Instandhaltungsaufträge auf der Linie, der Rufbereitschaftstechniker, die Kundentermine für die Aufträge der nächsten Woche. Die sechs Dinge sind die, die zählen, und sie sind auf einer Seite geschrieben, und die Seite ist der Umschlag.

Die ersten drei Entscheidungen, die der Agent treffen darf, stehen auf dieser Seite, und sie sind die drei, die die Studie als günstig, häufig und reversibel befunden hat.

Die erste ist die Zuggeschwindigkeits-Halte. Der Agent darf die Zuggeschwindigkeit um bis zu acht Prozent für bis zu fünfzehn Minuten reduzieren, wenn eine Zone driftet, und er darf keinen Brenner berühren, und er darf es nicht öfter als zweimal in einer Stunde ohne eine Person tun. Die zweite ist der Rüstvorgang. Der Agent darf einen Rüstvorgang um bis zu vier Stunden verschieben, in beide Richtungen, wenn die Verschiebung Linienzeit zurückgewinnt und keinen Kundentermin bricht. Die dritte ist der Techniker. Der Agent darf den Rufbereitschaftstechniker anrufen und bis zu 2.000 Euro Arbeit autorisieren, und er muss eine Nachricht mit einem Namen und einer Zeit hinterlassen, wenn der Anruf nicht beantwortet wird.

Drei Entscheidungen, eine Seite, und ein Absatz am unteren Rand, der besagt, was der Agent niemals tun darf, der länger ist als der Rest der Seite. Kein Brennermanagement. Keine Sicherheitsverriegelung. Keine Änderung an einem validierten Rezept. Kein Versand. Kein Kundenversprechen über das bereits im ERP stehende Datum hinaus. Kein Geld über 2.000 Euro hinaus. Keine Aktion an einem Los, das nicht von zwei Instrumenten gemessen wurde, was die Klausel ist, die später kam, im Mai, und auf die dieses Kapitel zurückkommen wird.

Die Seite wird von Ferrero unterschrieben, vom Eigentümer und von den Schichtleitern, und sie wird in der Glasbox ausgehängt, und sie ist das einzige Dokument im Projekt, das irgendjemand auf der Produktionsfläche jemals liest. Das ist keine Kritik an den anderen Dokumenten. Es ist eine Designregel: Wenn der Umschlag nicht auf eine Seite passt, ist er kein Umschlag, sondern eine Richtlinie, und eine Richtlinie ist etwas, dem die Leute nur nicken.

## Schatten

Die dritte Woche ist die, die die Gedanken ändert, und sie ändert sie, indem sie nichts tut.

Schattenmodus ist einfach zu beschreiben und schwer zu durchleben. Der Agent empfängt alles, entscheidet alles, was er entscheiden darf, und schreibt auf, was er getan hätte. Ein Mensch macht dann den Job wie gewohnt, ohne sich die Antwort des Agents anzusehen, bis zum Ende der Schicht. Am Ende der Schicht werden die beiden verglichen.

Drei Wochen lang hat nichts, was der Agent entscheidet, eine Auswirkung. Die Anlage läuft genau so wie zuvor. Und jeden Abend um halb elf sitzen Rea und Nava und Gatti in der Glasbox und lesen zwei Spalten: was die Anlage getan hat, und was der Agent getan hätte.

Die erste Woche bringt 96 Entscheidungen und 88 Übereinstimmungen. Die acht Meinungsverschiedenheiten sind das Dokument, an das sich das Projekt erinnern wird, und die wertvollste davon ist am neunten Tag.

Der Agent schlug vor, den Rüstvorgang am Donnerstag von vierzehn Uhr auf halb zwölf zu verlegen, um die vierzig Minuten wieder hereinzuholen, die durch eine Abweichung in der Nacht von Mittwoch verloren gegangen waren. Er hatte recht mit dem Zeitplan: Die Verlegung gewann die Zeit zurück und brach keinen Kundentermin, und die Rechnung war sauber. Er hatte unrecht mit den Formen. Der Satz für den eingehenden Artikel war an diesem Morgen um neun Uhr aus dem Lager gekommen und befand sich noch im Aufwärmofen, und der Ofenplan war auf einem Papieranhänger, der an der Wiege befestigt war, und der Anhänger war in keinem System, und der Agent wusste nicht, dass der Ofen existierte. Die Verlegung des Rüstvorgangs auf halb zwölf hätte einen kalten Formensatz auf die Maschine gebracht, und ein kalter Formensatz produziert Gläser mit einer Naht, die das Messgerät nicht besteht, und die Anlage hätte es am kalten Ende mit bereits 900 hergestellten Gläsern herausgefunden.

Gatti sagte nein, in der Besprechung, in einem Satz: „Die Formen sind nicht warm.“

Die Klausel, die daraus entstand, ist der beste Satz im Umschlag: Kein Rüstvorgang darf vor der Zeit des Aufwärm-Anhängers plus zwanzig Minuten geplant werden, und der Anhänger wird gescannt. Die Klausel kostete einen Barcodedrucker und zwei Tage Arbeit eines Technikers, und sie schloss ein Loch, das seit 2011 offen war, und niemand war jemals hineingefallen, weil die Männer, die den Rüstvorgang durchführen, den Ofen im Kopf hatten.

Dafür ist der Schattenmodus da. Es ist kein Test des Agents. Es ist ein Test der eigenen Aufzeichnungen der Anlage, durchgeführt von einem System, das keine Scham davor hat, die Frage zu stellen, die die Leute aus Höflichkeit nicht stellen, nämlich: Wo steht das geschrieben?

## Die zwei Bediener

Die sechste Woche ist der Pilot, und bis zur zwölften hat der Agent Autorität über die drei Entscheidungen auf der Seite, und die Anlage hat zwei Meinungen darüber, und beide haben recht.

Samuele Rota, dreiundzwanzig Jahre alt und seit vier Monaten in der Anlage, vertraut ihm völlig, und sein Vertrauen ist die Art, die einen Werksleiter beunruhigen sollte. Er tut, was die Gläser ihm sagen, und er prüft nicht, weil die Gläser in seiner Erfahrung noch nie falsch lagen, und seine Erfahrung ist vier Monate lang. Er ist der Bediener, den der Anbieter in die Fallstudie setzen wird.

Elia Gatti, der seit zweiundzwanzig Jahren in der Anlage ist und die Befugnis hat, die Linie anzuhalten, vertraut ihm nicht, und sein Misstrauen ist die Art, die ein Werksleiter schätzen sollte. Er liest das Protokoll jeden Morgen. Er prüft die Zuggeschwindigkeit gegen die Zonentemperatur von Hand, zweimal pro Woche, ohne einen Grund, den er formulieren kann. Er hat den Agenten in drei Monaten elfmal überstimmt, und neun von elf Überstimmungen waren unnötig, und er weiß es, und er überstimmt weiter, und die zwei, die notwendig waren, sind der Grund, warum er es weiterhin tun darf.

Die Anlage braucht beide von ihnen und sie braucht sie in diesem Verhältnis: eine Person, die das Werkzeug in seiner Geschwindigkeit nutzen wird, und eine Person, die ihm nicht glauben wird, und ein Protokoll, das beides aufzeichnet. Eine Anlage mit nur der ersten ist eine Anlage, die überrascht wird. Eine Anlage mit nur der zweiten ist eine Anlage, die ein teures Dashboard gekauft hat.

Das Change Management ist der schwierige Teil der neunzig Tage, und es ist schwierig aus einem Grund, den kein Projektplan enthält. Der Agent bedroht nicht den Arbeitsplatz des Bedieners. Er bedroht die informelle Autorität des Schichtleiters, und die informelle Autorität ist der Ort, an dem das wahre Wissen der Anlage lebt.

Ein Schichtleiter ist die Person, die weiß, dass die Formen zwanzig Minuten brauchen, dass der Scherbenanteil bei nassem Februar 39 sein sollte, dass der Techniker um zehn vor sieben kommt, wenn man ihm sagt, die Linie laufe. Dieses Wissen ist seine Position, und es steht nirgendwo geschrieben, und ein System, das es aufschreibt und danach handelt, hat ihm auf kleine und reale Weise etwas genommen. Er wird es nicht sagen, weil es klein klingt, und es ist nicht klein.

Die Antwort ist nicht, ihn zu beruhigen. Die Antwort ist, ihm den Umschlag zu geben. Der Schichtleiter ist die Person, die die Seite schreibt, und die Person, die sie ändern kann, und die Person, die gerufen wird, wenn der Agent einen zweiten Schlüssel will. Er verliert keine Autorität an den Agenten; er rückt eine Ebene auf, von der Entscheidung zur Festlegung der Bedingungen, unter denen sie getroffen wird. Das ist eine Beförderung, und sie muss als solche beschrieben werden, vor dem Eigentümer, sonst wird sie nicht geglaubt.

Dieselbe Idee ist fünfzig Jahre alt und kommt aus der Fabrik, die jeder zitiert und niemand kopiert. Bei Toyota, in den Jahrzehnten nach dem Krieg, baute Taiichi Ohno eine Linie, an der jeder Arbeiter eine Schnur ziehen und sie anhalten konnte. Die Schnur war nicht die Innovation; die Innovation war, was danach geschah, nämlich dass der Teamleiter kam, das Problem behoben wurde und niemand beschuldigt wurde. Eine Schnur, die eine Linie anhält und den Zieher anschreit, ist eine Schnur, an die niemand zieht. Der Andon funktioniert, weil die Befugnis, anzuhalten, der Person am nächsten zum Problem übertragen wird und die Unterstützung garantiert ist.

Der Agent ist ein Andon, der sich selbst zieht. Er bemerkt es, er hält an, was angehalten werden muss, und er ruft die Person, deren Job es ist zu kommen. Was er niemals werden darf, ist eine Schnur, die die Linie anhält und den Schichtleiter am Morgen erklären lässt.

W. Edwards Deming, der den Japanern 1950 die statistische Prozesskontrolle beibrachte und den Rest seines Lebens damit verbrachte, amerikanischen Managern zu sagen, dass sie es missverstanden hätten, brachte das Argument in einem Satz, den jeder Werksleiter an der Wand haben sollte: Die überwältigende Mehrheit der Probleme gehört dem System, nicht der Person. Ein Arbeiter kann einen Prozess nicht reparieren, der darauf ausgelegt wurde, den Fehler zu produzieren. Wenn das wahr ist, dann gehört die systemische Entscheidung dem System, und die Person ist frei für die Entscheidung, die wirklich ihre ist, nämlich die, die das System noch nie gesehen hat.

## Drei Sätze

Der Übergang hat einen Wortschatz, und er ist drei Sätze lang, und die Fabrik durchläuft sie in dieser Reihenfolge.

Der erste ist: *was ist spät, und warum*. Es ist eine Frage, und sie trägt keinerlei Autorität. Jeder kann sie stellen, und die Antwort kostet nichts, und die Antwort ist das erste, was eine Fabrik über sich selbst entdeckt: nicht, dass Dinge spät sind, was jeder wusste, sondern der Grund, der meist nicht der Grund in der Besprechung ist. Bei Vetreria Bosco war die erste Antwort, dass 61 Prozent der Verspätungen auf vier Entscheidungen zurückgingen, alle im Chargenhaus, keine davon auf dem kritischen Pfad, über den die Fabrik zwei Jahre lang gestritten hatte.

Der zweite ist: *was würdest du tun*. Es ist ein Vorschlag, und er trägt die Autorität einer Meinung. Der Agent antwortet mit einer Aktion, einem Grund, einer Zuversicht und einem Kostenpunkt, und der Mensch entscheidet. Dies ist der Satz des Piloten, und es ist der Satz, in dem die meisten Fabriken länger bleiben sollten, als sie wollen, weil es der Ort ist, an dem die Fabrik lernt, was der Agent weiß, und der Agent lernt, was die Fabrik akzeptieren wird.

Der dritte ist: *mach es und sag es mir*. Es ist eine Anweisung, und sie trägt Autorität. Der Agent handelt, und er berichtet, und der Bericht ist keine Höflichkeit; er ist der Preis der Autorität. Eine Fabrik, die *mach es* sagt, ohne das *sag es mir* zu verlangen, hat keine Autorität übertragen, sie hat sie aufgegeben.

Die drei Sätze sind auch die Leiter aus dem sechsten Kapitel, in der einzigen Form, die ein Werksleiter jemals verwenden wird. L0 ist ein System, das ausführt. L1 ist *was würdest du tun*. L2 ist *mach es und sag es mir*. L3 ist *mach es innerhalb des Umschlags und sag es mir, wenn du außerhalb bist*. L4 ist eine Fabrik, die das Ergebnis besitzt, und fast niemand ist dort, und diejenigen, die sagen, sie seien es, haben meist ein gutes Quartal mit einem System verwechselt.

Der Einwand gegen all dies ist, dass neunzig Tage eine Fiktion sind, und dass eine echte Fabrik zwei Jahre braucht, und dass der Zeitplan die Art von Ding ist, das ein Berater in einen Vorschlag setzt, um die erste Rechnung wie Fortschritt aussehen zu lassen.

Der Einwand hat recht mit den zwei Jahren und unrecht mit den neunzig Tagen, weil sie nicht dasselbe sind. Neunzig Tage ist nicht die Zeit, eine Fabrik zu verändern. Es ist die Zeit, die erste Übertragung von Autorität zu vollziehen, und sie klein genug zu machen, dass sie rückgängig gemacht werden kann. Ein Programm, das zwei Jahre braucht, um seine erste Übertragung zu erreichen, hat zwei Jahre ohne Beweise verbracht, und ein Programm ohne Beweise ist ein Programm, das vom Glauben des Sponsors lebt, und Sponsoren wechseln ihre Jobs.

Es gibt eine ehrliche Einschränkung. Die neunzig Tage setzen voraus, dass die Fabrik Daten hat: einen Historiker, ein MES, ein Instandhaltungssystem, ein ERP, das gelesen werden kann. Eine Fabrik ohne sie braucht eine Phase Null, und Phase Null dauert so lange, wie sie dauert, und kein Zeitplan sollte so tun, als ob nicht. Die Fabriken in diesem Buch hatten alle die Daten. Deshalb sind sie in diesem Buch.

## Tag Neunzig

Die Überprüfung ist am achten April, im Besprechungsraum neben dem Verkaufsbüro, und sie dauert zwei Stunden, und sie ergibt eine Seite.

Die mittlere Entscheidungslatenz beträgt vier Minuten, von drei Stunden und vierzig. Die Ausschussquote beim dünnwandigen Artikel beträgt 1,9 Prozent, von 3,4. Die Gesamteffektivität der Anlagen beträgt 74,5 Prozent, von 71,4, und der Gewinn liegt fast ausschließlich in Qualität und Leistung, und keiner davon liegt in der Verfügbarkeit, was die Zahl ist, die die Fabrik zwei Jahre lang verfolgt hat. Zwei Rüstungen pro Woche werden vom Agenten verschoben, und die Fabrik hat aufgehört, Donnerstagnachmittage an sie zu verlieren. Der Scherbenanteil hat zum ersten Mal seit Bestehen der Fabrik eine schriftliche Regel, und die Regel lautet 39 in einem nassen Monat und 41 in einem trockenen, und der Vorarbeiter im Chargenhaus hat sie geschrieben, und sie ist seine.

Die Seite hat auch eine Spalte, die die Fabrik nicht erwartet hat, nämlich die Liste der Dinge, die sich nicht bewegt haben. Der Ofen ist immer noch der Flaschenhals und wird es bis zum Wiederaufbau bleiben. Der Palettierer hält immer noch zweimal pro Woche wegen eines Sensors an, den niemand ausgetauscht hat. Der Kunde in Verona wartet immer noch auf einen Termin, den die Fabrik nicht versprechen kann, weil das Versprechen von einem Transportunternehmen abhängt, das seine Daten nicht teilt. Und Gatti überstimmt den Agenten immer noch etwa einmal pro Woche, und die Empfehlung der Überprüfung, schriftlich, ist, dass er es weiterhin tun sollte.

Die letzte Zeile der Seite ist die, die Ferrero zweimal liest. Sie besagt, dass der Umschlag jetzt das Dokument der Fabrik ist und nicht das des Anbieters, dass er in neunzig Tagen viermal geändert wurde, und dass die vier Änderungen das wertvollste sind, was das Projekt hervorgebracht hat, weil jede einzelne ein Ort ist, an dem die Fabrik etwas über sich selbst entdeckt hat, das sie aus Gewohnheit getan hat.

Der Raum leert sich. Ferrero bleibt einen Moment mit der Seite in der Hand stehen, und ich stelle ihr die Frage, die ich in jeder Fabrik gestellt habe, nämlich was sie einem Werksleiter sagen würde, der am Montag anfängt.

Sie denkt länger darüber nach, als ich erwarte.

„Fangen Sie nicht mit der Technologie an“, sagt sie. „Fangen Sie mit den vier Entscheidungen an, die Sie jeden Tag treffen und nicht erklären können. Finden Sie dann heraus, wer sie trifft, wenn Sie nicht da sind.“

Die ersten neunzig Tage enden dort, mit einer Seite, vier Änderungen und einem Schichtleiter, der das System immer noch einmal pro Woche überstimmt und zweimal pro Saison recht hat.

Ein Jahr später, um 6:38 Uhr morgens, wird das Telefon an der Wand still sein, weil der Anruf, der früher um 6:40 kam, bereits beantwortet wurde.
