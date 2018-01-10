Schema zum Download

https://github.com/laborluzern/space/files/1620615/9030010_s1.1.pdf

https://github.com/laborluzern/space/files/1620616/9030010_s2.1.pdf

https://github.com/laborluzern/space/files/1620617/9030011.3.pdf


Bedienungsanleitung für Werbetafel VISION 10
Inhaltsverzeichnis:
	Seite
Vorwort	3 Benutzung der Tasten	4 Steuercode für Parameter	5 Textfunktionen für den Textaufbau	6 Textfunktionen für den Textabbau	6 Uhr, Ein- und Ausschaltzeit programmieren	7 Speichererweiterung	9 Textblöcke programmieren	9 Textblöcke aufrufen	10 Textblöcke ändern	10 Textblöcke löschen	11 Blockverzeichnis anzeigen	11 Texte auf Externen Speicher kopieren	12 Texte von Externen Speicher lesen	12 Serielle Schnittstelle	12 Modus Menü	14 Programierbeispiele	15


Wir gratulieren Ihnen zur Wahl dieses modernen und leistungsfähigen Kommunikationsmittels. Mit dieser Bedienungsanleitung möchten wir Ihnen Ihren neuen Helfer vorstellen.
Nach dem ersten Einschalten des Geräts wird ein bereits programmierter Text angezeigt, es handelt sich um ein Text, der im Werk eingegeben wurde, und der auch jederzeit abrufbar bleibt. 
Das Gerät wird mit einer AT- kompatible Tastatur programmiert. Zum Programmieren stecken Sie den Tastaturstecker vorsichtig ein, die richtige Position ist mit einer Kerbe markiert. 
Um weiter zum Programmieren zu gelangen, müssen Sie die Taste <ESC> betätigen. Der Text bleibt stehen und ein blinkender Strich (Cursor), auf der rechten Seite  zeigt die aktuelle Stelle im Text. Alle Zeichen die Sie jetzt eingeben, werden in den bereits programmierten Text eingefügt. Den Modus Einfügen und Überschreiben wechselt man mit der Taste <Einfg>. Der Modus Überschreiben wird mit einem Rechteck dargestellt. Mit den Cursortasten (SONDZEICHEN 172 \f "Symbol",SONDZEICHEN 174 \f "Symbol") können Sie die gewünschte Stelle im Text finden.
Einen neuen Text können Sie an einer beliebigen Stelle eingeben. Zum Text gehören auch Steuercodes, die im späteren Ablauf Textfunktionen auslösen. Steuercodes werden nur im Programmiermodus durch ein Sonderzeichen dargestellt.
Die meisten Textfunktionen beziehen sich auf eine Display Zeile, ausgenommen sind nur die Funktionen von links oder rechts einlaufen (le und re).
Eine Display Zeile kann 20 Zeichen darstellen, Sonderzeichen nicht mitgerechnet.
Benutzung der Tasten:
	<ESC>	Wechsel zwischen Programmieren / Betrieb
Mit den folgenden Tasten kann im Programmiermodus die gewünschte Stelle im Text gewählt werden, wo Sie etwas einfügen oder ändern möchten:
	<SONDZEICHEN 174 \f "Symbol">	Text rollt nach links
	<SONDZEICHEN 172 \f "Symbol">	Text rollt nach rechts
	<Ende>SONDZEICHEN 174 \f "Symbol"	Springe zum Text Ende
	<Pos1>SONDZEICHEN 172 \f "Symbol"	Springe zum Text Anfang
	<Bild SONDZEICHEN 173 \f "Symbol">	Springe eine Zeile zurück
	<Bild SONDZEICHEN 175 \f "Symbol">	Springe eine Zeile vor 
	<TAB>	Springe zum nächsten Steuercode
	<SONDZEICHEN 241 \f "Wingdings"> + <TAB>	Springe zum nächste "Bild Ein"
	<SONDZEICHEN 231 \f "Wingdings">	Ein Zeichen links vor dem Cursor löschen und Text von links nachrücken
	<Entf>	Ein Zeichen an der Cursorstelle löschen und Text von rechts nachrücken
	<Einfg>	Zwischen Modus "Einfügen" und "Überschreiben" wechseln
	<F1>	Zeigt eine Kurzbeschreibung für den Steuercode, der sich an der Cursorstelle befindet.
	<F2>	Aktuellen Text abspeichern (mit J bestätigen)
	<F3>	Zuletzt gespeicherte Text abrufen (mit J bestätigen)
	<F4>	Block Menü aufrufen
	<F5>	Alles ab dem Textanfang bis zum Cursor löschen (mit J bestätigen)
	<F6>	Alles ab dem Cursor bis zum Textende löschen (mit J bestätigen)
	<F7>	RS 232 Menü (Serielle Schnittstelle)
	<F8>	Gerätemodus umschalten (Modus Menü)
	<F9>	Lampentest (Lampen mit Tasten 0 bis 9 einschalten; mit ESC zurück zur Programmierung)
	<F10>	Interne Uhr und Timer Zeiten anzeigen / verstellen (mit ESC zurück zur Programmierung)
	<F11>	Eprom Version anzeigen
	<F12>	Testprogrammen aufrufen
Der neue Text wird einfach wie mit einer Schreibmaschine eingegeben, an jeder Stelle können Sie einen Steuercode (immer zweistellig) eingeben. Die Eingabe des Steuercodes wird mit der Taste <Alt> eingeleitet. Danach erwartet das Gerät eine zweistellige Kurzbezeichnung, z.B. re (rechts einlaufen). Jede Textfunktion wird im Text mit einem Sonderzeichen dargestellt. Um nachträglich festzustellen, welche Textfunktion programmiert wurde, können Sie den Cursor auf das Sonderzeichen positionieren, und die Taste <F1> betätigen, danach erscheint eine Kurzbeschreibung der Textfunktion.
Steuercode für die Textfunktionen werden mit Sonderzeichen dargestellt.
EINBETTEN MSDraw   \* FormatVerbinden steht für eine Textfunktion (Text einrollen, Text ausrollen....)
EINBETTEN MSDraw   \* FormatVerbinden steht für sonstige Parameter (Bild einschalten, Pause...)
EINBETTEN MSDraw   \* FormatVerbinden steht für Blockaufruf
Steuercode für Parameter
<Alt>	b0..b9	Bild 0 bis 9 einschalten
<Alt>	ba	Alle Bilder ausschalten
<Alt>	p1..p9	Pause 1 bis 9 sec.
<Alt>	s1..s9	Geschwindigkeit 1..9 setzen (s1 = schnell; s9 = langsam)
<Alt>	h0..h9	Helligkeit 0..9 setzen 
<Alt>	f1..f9	Blinkgeschwindigkeit 1..9 setzen 
<Alt>	d0	Datum anzeigen
<Alt>	u0	Uhrzeit anzeigen
<Alt>	re	Text läuft von rechts nach links (endlos oder bis zum nächstem Steuercode)
<Alt>	le	Text läuft von links nach rechts (endlos oder bis zum nächstem Steuercode)
<Alt>	fr	Funktion zum Einfrieren (Trennzeichen), nützlich z.B. bei der Funktionsfolge Blinken - nicht blinken - blinken
<Alt>	xx	Blockaufruf für Block Nummer xx
<Alt Gr>	Mittels dieser Taste werden verschiedene Länderspezifische Tasten aufgerufen (Sondertasten)

Werkseitig programmierten Text aufrufen
Löschen Sie den Arbeitsspeicher mit <F5>+<F6>, speichern Sie ab mit <F2> und anschließend laden Sie wieder mit <F3>. Alle Funktionen müssen Sie mit Ja <J> bestätigen
Folgende Steuercodes beziehen sich immer auf eine Displayzeile mit 20 Buchstaben
Textfunktionen für den Textaufbau einer Displayzeile (Erscheinungsfunktion)
<Alt>	ls	von links einschießen (einzeln schnell)
<Alt>	rs	von rechts einschießen (einzeln schnell)
<Alt>	oe	von oben einrollen
<Alt>	ue	von unten einrollen
<Alt>	ap	auf einmal einspringen 
<Alt>	om	öffnen von der Mitte 
<Alt>	wl	von links einwischen
<Alt>	wr	von rechts einwischen
<Alt>	wm	von der Mitte einwischen
<Alt>	sl	von links einzeln schreiben
<Alt>	sr	von rechts einzeln schreiben
<Alt>	eo	Buchstaben fallen einzeln von oben
Textfunktionen für den Textabbau einer Displayzeile (löschen)
<Alt>	ua	nach unten ausrollen
<Alt>	oa	nach oben ausrollen
<Alt>	cm	schließen in der Mitte
<Alt>	al	von links auswischen
<Alt>	ar	von rechts auswischen
<Alt>	am	in die Mitte auswischen
<Alt>	ll	von links einzeln löschen
<Alt>	lr	von rechts einzeln löschen
<Alt>	el	einzeln nach links
<Alt>	er	einzeln nach rechts
<Alt>	du	Anzeige dunkel (Anzeige auf einmal löschen)
<Alt>	bl	Anzeige blinken lassen (Funktion Pause muß folgen, womit die Blinkdauer festgelegt wird) Die Blinkgeschwindigkeit muß man mit der Funktion f1..f9 vorher definieren.
Die Textfunktionen können Sie beliebig kombinieren, so daß z.B. die Buchstaben von oben fallen, stehen bleiben, blinken und von links gelöscht werden.
Den eingegebenen Text können Sie immer mit der Taste <ESC> ablaufen lassen, mit dem nächsten Druck auf die Taste <ESC> kommen Sie wieder an die gleiche Stelle im Text zurück.
Nach dem Steuercode, der sich auf eine Displayzeile mit 20 Buchstaben bezieht, (z.B. ls, rs, oe, ue, usw.) muß nach der Eingabe des Textes ein weiterer Steuercode eingegeben werden, um die nächste Funktion festzulegen. Werden weniger als 20 Buchstaben eingegeben, wird der Rest freigelassen, werden mehr eingegeben (bis zum nächstem Steuercode), werden diese Zeichen nicht beachtet.
Wichtig!!!
Sie können den, mit Taste <F2> ,gespeicherten Text wieder in den Arbeitsspeicher laden, wenn Sie die Taste <F3> betätigen. Mit dieser Funktion wird der Arbeitsspeicher überschrieben. Um ein versehentliches überschreiben zu verhindern, müssen Sie die Sicherheitsabfrage mit <J> bestätigen.
Uhr, Ein- und Ausschaltzeiten programmieren
Mit Betätigung der Taste <F10> im Programmiermodus wird das Zeitmenü gewählt. In diesem Menü können Sie drei Einstellungen vornehmen, die interne Uhr einstellen, Einschaltzeit und Ausschaltzeit programmieren.
Mit den Cursortasten (SONDZEICHEN 173 \f "Symbol",SONDZEICHEN 175 \f "Symbol") wird zwischen Uhr, Ein- oder Ausschaltzeit gewählt, Drücken Sie die Taste <ENTER>, können Sie die gewählte Zeit verändern. Mittels der Cursortasten (SONDZEICHEN 172 \f "Symbol",SONDZEICHEN 174 \f "Symbol") positionieren Sie den Cursor unter die zu verstellende Ziffer. Der Wert wird mit den Cursortasten (SONDZEICHEN 173 \f "Symbol",SONDZEICHEN 175 \f "Symbol") verstellt.
Anschließend wird der neue Wert mit der Taste <ENTER> übernommen und gespeichert. Mit der Taste <ESC> können Sie jederzeit die Programmierung unterbrechen.
Wenn die programmierte Zeit lediglich auf Null zurückgesetzt werden soll, wird dies mittels der Taste <0> gemacht.

Anzeige Uhrzeit17.06.9314:00TagSONDZEICHEN 200 \f "Wingdings"MonatJahrSONDZEICHEN 200 \f "Wingdings"SONDZEICHEN 200 \f "Wingdings"MinuteSONDZEICHEN 200 \f "Wingdings"SekundeSONDZEICHEN 200 \f "Wingdings"
Anzeige EinschaltzeitEIN:17.9314:38:00TagSONDZEICHEN 200 \f "Wingdings"MonatSONDZEICHEN 200 \f "Wingdings"JahrSONDZEICHEN 200 \f "Wingdings"StundeSONDZEICHEN 200 \f "Wingdings"MinuteSONDZEICHEN 200 \f "Wingdings"SekundeSONDZEICHEN 200 \f "Wingdings"Anzeige AusschaltzeitAUS:17.06.9300TagSONDZEICHEN 200 \f "Wingdings"MonatSONDZEICHEN 200 \f "Wingdings"JahrSONDZEICHEN 200 \f "Wingdings"StundeSONDZEICHEN 200 \f "Wingdings"MinuteSONDZEICHEN 200 \f "Wingdings"SekundeSONDZEICHEN 200 \f "Wingdings"
Nachdem eine Ein- und Ausschaltzeit programmiert wurde, schaltet sich das Gerät zu den programmierten Zeiten automatisch Ein und Aus.
Wird als Monat und Tag die 00 eingegeben, schaltet sich das Gerät täglich Ein und Aus
Wird auch die Uhr und auf 00 gesetzt, bleibt die Timerschaltung ohne Funktion, das Gerät läuft ununterbrochen.
Wird das Gerät durch den Timer abgeschaltet, befindet es sich im "Standby Modus". Im "Standby Modus", blinkt rechts im Sekundentakt ein Punkt.
OPTION:
Speichererweiterung mit dynamischer Speicherverwaltung
Wenn ein größerer Speicherbedarf zu erwarten ist, (mehr als ca. 2.000 Zeichen) oder Sie wollen mehrere Texte speichern, kann das Gerät mit einem erweitertem Speicher ausgerüstet werden.
Textblöcke programmieren
Textblöcke sind Texte mit programmierbarer Ein- und Ausschaltzeit. Blöcke werden unter einer Blocknummer abgespeichert, und später über diese Blocknummer aufgerufen. In einem Block können weitere Blöcke aufgerufen werden. Ausnahme : Blöcke dürfen sich nicht selbst Aufrufen, z.B. im Text für Block 10 ist ein Aufruf für Block 10 unzulässig. Texte die mehrmals vorkommen, können als separater Block gespeichert werden. Textblöcke sind nur in Ihrer programmierten Ein- / Ausschaltzeit aktiv !
Es ist sinnvoll, für jedes Bild einen "Bildblock" zu erstellen z.B. Block 10 zu Bild 0, Block 11 zu Bild 1... Zusätzlich erstellen Sie einen "Hauptblock", z.B. Block 20, in diesem können Sie die "Bildblöcke" aufrufen.
Wie üblich fangen Sie mit dem Löschen vom Arbeitsspeicher an, ebenso kann als Vorlage ein anderer Text benutzt oder abgeändert werden. Danach müssen Sie den Timervorspann kontrollieren oder ändern. Der Timervorspann entspricht der eingestellten Ein / Ausschaltzeit im Zeitmenü. Die Arbeitsweise dazu ist oben im Absatz "Uhr, Ein- und Ausschaltzeiten programmieren" beschrieben. Sie können den Textblock mit der Taste <ESC> ablaufen lassen, um sich über der Werbewirksamkeit zu überzeugen.
Hinweis: Um sicherzustellen daß die Blöcke in einer beliebigen Reihenfolge einwandfrei ablaufen, sollten Sie am Anfang eines Blocks immer den Steuercode und veränderbare Parameter (Geschwindigkeit, Helligkeit, usw.) definieren, sonst werden diese vom vorherigen Block übernommen.
Nachdem ein Block im Arbeitsspeicher einwandfrei läuft, können Sie ihn abspeichern. Dazu müssen Sie die Taste <F4> drücken:
Es erscheint: "Block Menü Wahl:_ "
Eingeben:                      sa (save)
Es erscheint: "Save Block Nr.   0"
Nummer eingeben  10...95.
Es erscheint:    "   Bitte Warten   " und nach einer kurzer Zeit ist der Block unter der eingegebenen Nummer abgespeichert. Es ist sinnvoll wenn Sie sich Nummer, Parameter und Text der Blöcke notieren, um einen Überblick zu behalten.
Block im Text aufrufen
Einen bereits programmierten Block kann man im Haupttext beliebig oft aufrufen. Nachdem die gewünschte Stelle im Text an der Cursorstelle steht, die Taste <Alt> drücken und die zweistellige Blocknummer eingeben. Ein Blockaufruf im Text wird mit EINBETTEN MSDraw   \* FormatVerbinden dargestellt 
Block ändern
Zum Ändern muß der gewünschte Block in den Arbeitsspeicher geholt werden, vorher müssen Sie allerdings den Arbeitsspeicher löschen.
Taste <F4> drücken:
Es erscheint:	"Block Menü Wahl:_ "
Eingeben:                      lo  (load)    
Es erscheint:	"Load Block Nr. __"
Nummer eingeben 10...95 
Es erscheint:	"   Bitte Warten   " und nach einer kurzen Zeit ist der Block im Arbeitsspeicher. 
Um den Block auf die letzte Stelle im Text holen (wo also Arbeitsspeicher nicht leer ist) kann anstatt lo (load) die Tastenkombination ho (holen) eingegeben werden
Jetzt kann der Block wie alle anderen Texte bearbeitet werden, oder die Zeiten können geändert werden. Danach können Sie den Block wieder abspeichern wie oben unter "Block programmieren" beschrieben.
Block löschen
Zum Löschen von einem Block im Blockspeicher erst die Taste <F4> drücken:
Es erscheint:	"Block Menü Wahl:_ "
Eingeben:                      de (delete)
Es erscheint:	"Delete Block Nr.__"
Nummer eingeben 10...95 
Es erscheint:	"   Bitte Warten   " und nach einer kurzer Zeit ist der Block im Blockspeicher gelöscht.
Blockverzeichnis anzeigen
Wenn Sie die gespeicherten Blöcke auflisten wollen, müssen Sie die Taste <F4> drücken:
Es erscheint:	"Block Menü Wahl:_ "
Eingeben:                      di (directory)
Es erscheint links die Blocknummer, gefolgt vom Textanfang . Weiter können Sie das Verzeichnis mit den Cursortasten (SONDZEICHEN 173 \f "Symbol",SONDZEICHEN 175 \f "Symbol") durchblättern. Mit <ESC> kehren Sie wieder in den Programmiermodus zurück.
OPTION: 
Übertragungsstecker (Externer Speicher)
Mit einem Übertragungsstecker können Sie den ganzen Arbeitsspeicher in den externen Speicher übertragen. 
Arbeitsspeicherinhalt in den externen Speicher kopieren:
Drücken Sie die linke <SONDZEICHEN 241 \f "Wingdings"> Taste + <F2>, im Programmiermodus.
Es erscheint:	"Extern save ?  J/N"
mit "J" bestätigen, dann wird der Arbeitsspeicher in den externen Speicher kopiert.
Arbeitsspeicherinhalt aus dem externen Speicher lesen:
Drücken Sie die linke <SONDZEICHEN 241 \f "Wingdings"> Taste + <F3>, im Programmiermodus.
Es erscheint:	"Extern load ? J/N"
mit "J" bestätigen, dann wird der Inhalt aus den externen Speicher in den Arbeitsspeicher geholt.
OPTION: 
Serielle Schnittstelle
Das Gerät kann auch mit einer seriellen Schnittstelle (RS 232) erworben werden. Mit dieser Schnittstelle ist es dann möglich, den Arbeitsspeicher in ein Fremdgerät zu übertragen, b.z.w. aus dem Fremdgerät den Arbeitsspeicher zu lesen. Als Fremdgerät kann entweder ein Vorführkoffer, ein PC, oder eine Werbetafel genutzt werden.
Das Bediengerät muß eine zweite Tastaturbuchse, oder einen Zusatzadapter haben. In der ersten Buchse bleibt die Tastatur, die zweite Buchse muß mit der Tastaturbuchse des Zweitgeräts verbunden werden. 
Arbeitspeicher zum Fremdgerät übertragen:
Taste <F7> im Programmiermodus drücken:
Es erscheint:	"  RS232 Menü:     "
Eingeben:                      as  (Arbeitsspeicher senden)    
Es erscheint:	"  BITTE WARTEN    "
Nach ein paar Sekunden, wurde der Text in den Hintergrundspeicher ins Fremdgerät übertragen. Zum aktivieren des Textes, am Fremdgerät, müssen Sie die folgende Funktion ausführen.
Den übertragenen Text im Fremdgerät starten:
Taste <F7> im Programmiermodus drücken:
Es erscheint:	"  RS232 Menü:     "
Eingeben:                      aa  (Arbeitsspeicher ausführen)    
Nun wird der vorher übertragene Text im Fremdgerät, in den Arbeitsspeicher geholt und gestartet. Zum dauerhaften abspeichern müssen Sie noch die nächste Funktion ausführen.
Den übertragenen Text im Fremdgerät abspeichern:
Taste <F7> im Programmiermodus drücken:
Es erscheint:	"  RS232 Menü:     "
Eingeben:                      aw  (Arbeitsspeicher write)    
Damit wird der vorher übertragene Text, im Fremdgerät, dauerhaft im Speicher abgelegt.
Arbeitsspeicherinhalt vom Fremdgerät holen:
Taste <F7> im Programmiermodus drücken:
Es erscheint:	"  RS232 Menü:     "
Eingeben:                      ae  (Arbeitsspeicher empfangen)
Jetzt sendet das Fremdgerät seinen Arbeitsspeicher, danach beginnt die Ausführung im Bediengerät.
OPTION: 
Serielle Schnittstelle mit PC verbinden
Wenn das Gerät mit einer seriellen Schnittstelle (RS 232) ausgestattet ist, kann man auch ein PC anschließen und als Speichermedium benutzen. Erst muß in dem Moduswahllmenu der PC Modus eingeschaltet werden. Dazu die Taste F8 drücken und dann Kürzel pc eingeben. Damit wird die Schnittstelle mit 9600 Baud, 1 Stop Bit, no Parity initialisiert. Die Schnittstelle wird mit dem speziellem Verbindungskabel mit der PC Schnittstelle verbunden und ein geeignetes PC Terminalprogramm muß gestartet werden. Mit der PC Taste „ENTER“ werden die beiden Geräte verbunden und man kann mit der Übertragung anfangen Als Übertragungsprotokoll wird XMODEM Chksum verwendet. 
Weitere Möglichkeiten im Modus Menü (Wahl mit F4):
la	Tastatur und Anzeige lateinisch
ru	Tastatur und Anzeige Russisch (kyrillisch)
no	Ablauf vom Text und Bilder normal, Bilder werden nach den Steuerkods 	im Arbeitsspeicher geschaltet.
se	Separate Ablauf vom Text und Bilder. Die Bildfunktionen im Hauptablauf werden nicht ausgeführt, die Bilder werden nach dem Inhalt des Block 90 geschaltet. Mit dieser Funktion können die Bilder unabhängig und dauerhaft in einer bestimmten Reihenfolge geschaltet werden, in dem Arbeitsspeicher läuft unabhängig davon ein beliebige Text.
vi	RS232 Verbindung Typ Vision (zwei gleichwertige Geräte)
pc	RS232 Verbindung Typ PC (Verbindung mit einer PC)
mo	RS232 Verbindund über einen Telefonmodem Programierbeispiele:
Einen Text von der Mitte öffnen, 3 Sekunden warten, nach unten ausrollen Text: "Hallo World"
EingabeKommentar<Alt > <s> <9>Steuercode "Geschwindigkeit 9"<Alt> <o> <m>Steuercode "öffnen von Mitte"Hallo WorldTexteingabe<Alt> <p> <3>Steuercode "Pause 3 Sekunden<Alt> <u > <a>Steuercode "nach unten ausrollen"<Leerzeichen>Muß als letztes Zeichen im Text stehen
In der Anzeige steht nun:		EINBETTEN MSDraw   \* FormatVerbindenHallo WorldEINBETTEN MSDraw   \* FormatVerbindenEINBETTEN MSDraw   \* FormatVerbinden Mit der Taste ESC Können Sie den Text ablaufen lassen.

Noch ein Beispiel:

 ESCWechsel zum Programmiermodus<F5-F6>Text löschenAltb1Alts4Geschwindigkeit „4“AltreRechts einlaufenTEXT eingeben zB.: Heute im Angebot...Alts1Neue GeschwindigkeitAltomErscheinungsbefehl:.öffnen von der Mitte Text Schlagwort max.20 Zeichen. zB. WurstsalatAltp2AltBlinkfrequenz 1 festlegenAltAnzeige blinken lassenp2Blinkdauer festlegen zB.2 sec.AltuaText „Wurstsalat“ unten ausrollenF2Text abspeichernBlock-Menue-Wahl (nur bei Option aktivierbar)SASAVE = Speichern Block Nr.eingeben10Text auf Block 10 abgespeichertESCWechsel in Betrieb

