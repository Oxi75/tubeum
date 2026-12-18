# Changelog

Alle nennenswerten Änderungen an Tubeum. Format nach
[Keep a Changelog](https://keepachangelog.com/de/1.1.0/), Versionen nach
[Semantic Versioning](https://semver.org/lang/de/).

## [0.45.5] – 2026-12-18

### Geändert
- **Anleitung:** alle Bilder neu (Menü mit Reitern, Bedienelemente des OWF 56 mit TA/TB), neu mit
  Bildern von Plattenspieler und Tonbandgerät; Bezeichnungen in der Übersicht angepasst
  (Senderwahl, Bässe, Richtantenne).

## [0.45.4] – 2026-12-18

### Behoben
- **Tonband:** Das Band zwischen Spulen und Tonkopf liegt nicht mehr über den Spulen, sondern
  hinter der vorderen Spulenscheibe (durch die Fenster sichtbar).

## [0.45.3] – 2026-12-18

### Behoben
- **Tonband:** Die Spulen drehen bei der Wiedergabe richtig herum (gegen den Uhrzeigersinn, passend
  zum Bandweg); die Stopp-Taste ist schwarz beschriftet wie die übrigen Tasten.
- **Plattenspieler/Tonband:** Nach dem Verschieben des Schiebers unter dem Gerät blieben Zeit und
  Schieber auf der gezogenen Stelle stehen, obwohl das Stück weiterlief – jetzt läuft die Anzeige
  weiter.
- Wird bei ausgeschaltetem Radio ein Band bzw. eine Platte auf ein laufendes Gerät gelegt, läuft
  es sicher an.

## [0.45.0] – 2026-12-18

### Neu
- **Menü mit Reitern:** Das Menü des Radios hat bei Radios mit TA/TB die Reiter **Senderliste**,
  **Schallplatten** und **Tonbänder**. Darüber bleiben Radioregal, gemeinsame/eigene Liste sowie
  Export und Import. ☰ oben rechts öffnet die Senderliste, ☰ am Plattenspieler bzw. Tonband gleich
  dessen Reiter.
- **Handy und kleine Fenster:** Eingeklappte Geräte sind runde Knöpfe in der Knopfleiste unter ☰
  und liegen nicht mehr über dem Radio.
- Aufgeklapptes Gerät am Handy: Die **Teilung** zwischen Radio und Gerät lässt sich am Griff
  verschieben (Doppeltipp = zurück), gemerkt für hochkant und quer. Das Gerät wird mit kleiner;
  wird es knapp, verschwinden nacheinander Plattenkiste bzw. Bandkartons, Überschrift, ☰ und die
  Abspielleiste.

### Geändert
- **Plattenspieler und Tonband laufen unabhängig vom Radio**, wie echte Geräte: Steht der
  Schalter auf Start, läuft es und das Stück schreitet voran – auch bei ausgeschaltetem Radio oder
  einer anderen Quelle. Auf Stopp steht es, auch wenn TA bzw. TB gedrückt wird. Zu hören ist es
  weiterhin mit Radio an und Taste TA bzw. TB.

## [0.44.2] – 2026-12-18

### Neu
- **Plattenspieler und Tonbandgerät:** Radios mit den Tasten TA bzw. TB haben jetzt ein eigenes
  Gerät daneben – einen Phonokoffer mit Plattenwechsler (um 1958) und einen Tonbandkoffer
  (um 1962). Eingeklappt stehen sie als Schilder unten links bereit; am PC schweben sie neben dem
  Radio (verschiebbar), am Handy liegen sie unten bzw. im Querformat links.
- Die Geräte sind unabhängig vom Radio: Platte oder Band wählen und starten geht jederzeit, zu
  hören ist es erst mit eingeschaltetem Radio und gedrückter Taste TA bzw. TB. Die Taste klappt
  das Gerät auf, eine andere Quelle klappt es zu – Platte, Stelle und Einstellungen bleiben. Ein
  gestartetes Gerät dreht sichtbar weiter, die Musik wartet aber an ihrer Stelle.
- Plattenspieler: Die Platte dreht mit ihrer Drehzahl (Schellack 78, Single 45, LP 33), der
  Drehzahl-Wähler lässt sich umschalten (16 · 33 · 45 · 78) – schneller und höher bzw. langsamer
  und tiefer. Der Tonarm zeigt die Stelle; ziehen setzt ihn woanders auf – ohne Lift kratzt die
  Nadel erst hörbar über die Platte. Lift-Hebel, Start/Stopp mit Anlauf und Auslauf (der Arm
  bleibt dabei liegen), am Ende kommt die nächste Platte.
- Tonband: Spulen mit wachsendem Wickel, Klaviertasten ◀◀ ▶ ■ ▶▶ ❚❚ mit Umspulgeräusch, Spulen
  von Hand wischen, Zählwerk mit Nullstellung, magisches Auge EM87 als Aussteuerung und
  Geschwindigkeits-Wähler (4,75 · 9,5 · 19 cm/s).
- Unter dem Gerät: Stelle mit Schieber, voriges/nächstes Stück, Plattenkiste bzw. Bandkartons.
- **Podcasts als Tonband:** In den Einstellungen unter Tonbänder → „Podcast hinzufügen …“ in der
  ARD Audiothek und im Podcast-Verzeichnis suchen oder eine Feed-Adresse eingeben. Die Folgen sind
  die Stücke auf dem Band; jedes Band merkt sich Folge und Stelle („weiter, wo ich war“). Im Menü
  des Radios stehen die Folgen zur Auswahl. Es gibt nur Podcasts, deren Anbieter die
  Klangbearbeitung erlaubt.
- **Sperrbildschirm** bei Platte und Band: Titel bzw. Folge, Fortschritt, 15 s zurück / 30 s vor,
  nächstes Stück; Pause hält das Gerät an.

## [0.40.10] – 2026-12-11

### Geändert
- Zurück-Taste: schließt zuerst ein offenes Fenster (Radioregal, Menü, Katalog); sonst erscheint
  „Zum Beenden nochmal ‚Zurück‘“. Das gilt jetzt auch, wenn Tubeum im Radioregal startet.
- Statusleiste und Bedientasten des Handys bleiben immer sichtbar, Tubeum liegt dazwischen – sie
  überdecken die App auch nach der Rückkehr aus dem Hintergrund nicht mehr. Bereits installierte
  Apps übernehmen das unter Umständen erst nach einer Neuinstallation.
- Der Schalter „Anzeige-Protokoll einblenden“ steht jetzt im Menü des Radioregals unter
  „Sonstiges“.

## [0.40.9] – 2026-12-11

### Geändert
- Zurück-Taste auf der Radioansicht: Der Hinweis „Zum Beenden nochmal ‚Zurück‘“ erscheint jetzt
  zuverlässig (der Schutz wird erst bei der ersten Berührung eingerichtet).

### Neu
- Info → Technik: „Anzeige-Protokoll einblenden“ – zeigt zur Fehlersuche oben links, was beim
  Zurückgehen und beim Wechsel in den Hintergrund passiert, samt Bildschirmmaßen. Bleibt nur auf
  dem Gerät.

## [0.40.8] – 2026-12-11

### Geändert
- Zurück-Taste auf der Radioansicht: Ein erstes „Zurück“ zeigt den Hinweis „Zum Beenden nochmal
  ‚Zurück‘“, erst ein zweites verlässt die App. Vorher landete Firefox auf Android dabei auf
  einer leeren Seite.
- Die Ansichtsleiste unten soll nach der Rückkehr aus dem Hintergrund nicht mehr unter den
  Bedientasten des Handys liegen: Die App misst den sichtbaren Bereich dann neu.
- Handy im Querformat: Die Knöpfe stehen senkrecht am rechten Rand, die Ansichtsleiste senkrecht
  am linken – das Radio bekommt die volle Höhe.

## [0.40.6] – 2026-12-10

### Geändert
- Das Radio füllt die Ansicht besser aus: Eingepasst wird nur noch das Gerät selbst, nicht der
  leere Rand um das Foto. Beim Drehen bleibt es trotzdem gleich groß.
- Die Leiste zum Umschalten der Ansichten unten und die Knöpfe oben rechts liegen nicht mehr
  über dem Radio – Bedienelemente bleiben frei.
- Das Vorführradio OWF Groß-Super-Stereo 56 kommt in der neuen Fassung mit (neue Bilder,
  Drucktasten, TB, Suchlaufwippe).

## [0.40.1] – 2026-12-10

### Geändert
- Tubeum startet jetzt immer ausgeschaltet: mit dem letzten Radio in der Frontansicht oder im
  Radioregal. Die Einstellung „Beim Start: Letztes Radio, wie verlassen“ ist entfallen.
- Lag die App nur im Hintergrund, geht es unverändert an derselben Stelle weiter.

## [0.40.0] – 2026-12-10

### Neu
- **Sortieren im Radioregal:** Über den Regalen wählst du **Eigene** (deine Reihenfolge),
  **Baujahr** (dann nach Hersteller) oder **Hersteller** (dann nach Baujahr). „Eigene“ stellt
  deine Reihenfolge jederzeit wieder her. Verschiebst du ein Radio, während sortiert ist, wird
  diese Sortierung zu deiner neuen eigenen Reihenfolge.
- Am PC/Mac ziehst du Radios im Regal einfach mit der Maus an eine andere Stelle.

### Geändert
- Der Schimmer um das laufende Radio ist kräftiger und pulsiert nicht mehr.

## [0.39.0] – 2026-12-10

### Neu
- **Radios im Regal verschieben:** Rechtsklick bzw. langes Antippen auf ein Radio → **Im Regal
  verschieben**, dann das Radio an die gewünschte Stelle ziehen. Eine Leuchtmarke zeigt, wo es
  landet. Die Reihenfolge bleibt gespeichert; neu geladene Radios kommen ans Ende.
- Am PC erscheint beim Überfahren eines Radios oben rechts ein **✕** – damit nimmst du es nach
  Rückfrage aus dem Regal.
- Das laufende Radio hat im Regal einen hellen, langsam pulsierenden Schimmer.

### Geändert
- Auch das gerade gewählte bzw. laufende Radio lässt sich jetzt aus dem Regal nehmen; danach ist
  sein Nachbar gewählt.

### Behoben
- Schilder unter den Radios überlappten sich, wenn sie breiter als das Radio waren.

## [0.38.0] – 2026-12-09

### Neu
- **Wellenschalter mit TA/TB:** Ein Drehschalter für die Wellenbereiche kann jetzt auch auf
  Plattenspieler (TA) oder Tonband (TB) schalten – wie beim echten Gerät. Auf jeder Band-Stellung
  spielt das Radio wieder Rundfunk, das zuletzt gewählte Band bleibt gemerkt.
- Radios mit so einem Schalter bieten die Auswahl für Platten bzw. Tonband an.

### Geändert
- Neue Formatstufe 18. Radios mit TA/TB am Wellenschalter brauchen Tubeum 0.38.0 oder neuer.

## [0.37.8] – 2026-12-08

### Neu
- **Beim Start:** Du wählst, womit Tubeum öffnet – mit dem letzten Radio ausgeschaltet (wie
  bisher), mit dem letzten Radio so, wie du es verlassen hast (lief es, dann gleich wieder mit
  warmen Röhren; zu hören ab dem ersten Antippen, das verlangt der Browser), oder immer im
  Radioregal.
- Neues Radio im Katalog: **Grundig RF 145** (1966) aus eigenen Fotos.

### Geändert
- Das Menü im Radioregal heißt jetzt **Einstellungen** und hat einen vierten Reiter
  **Sonstiges**: Startverhalten, Sprache, Info & Datenschutz, Link zur [Anleitung](ANLEITUNG.md)
  und Versionsnummer. Sprache und Startverhalten stehen nicht mehr im Menü des Radios.

### Behoben
- Radioregal: Stand unter einem Radio ein großes Gerät, ließ sich das „i“ des oberen Radios nicht
  anklicken – stattdessen wurde eines der Radios gewählt.

## [0.37.4] – 2026-12-06

### Geändert
- **iPhone und iPad:** Dort müssen alle Browser – auch Chrome und Firefox – Apples eigene Technik
  benutzen. Je nach iOS-Version liefen Sender dadurch am Klang des Radios vorbei: sofort volle
  Lautstärke nach dem Einschalten, Lautstärkeregler und Röhrenklang ohne Wirkung. Tubeum erkennt
  das jetzt nach wenigen Sekunden und spielt Sender auf diesem Gerät als „Originalton“. Der
  Sender bleibt dann stumm, bis die Röhren warm sind, bei zugedrehtem Regler und beim Verstimmen;
  die Lautstärke regelst du mit den Tasten am Gerät.
- Tubeum spielt auf dem iPhone auch bei eingeschaltetem Stumm-Schalter (ab iOS 17) und nimmt
  die Wiedergabe nach einem Anruf oder dem Sperrbildschirm bei der nächsten Berührung wieder auf.
- Beim ersten Start auf iPhone/iPad erklärt ein Hinweis, was dort nicht geht; ebenso die
  [Anleitung](ANLEITUNG.md).
- Info-Fenster: aufklappbare Technik-Angaben zur Wiedergabe – hilfreich für Fehlermeldungen.
- Richtiggestellt: Geladene Radios brauchen selbst kein Netz, Sender aber schon – ohne Netz
  spielen nur eigene Schallplatten und Tonbänder.
- Neues Radio im Katalog: **Philips Capella 663** aus eigenen Fotos.

## [0.37.0] – 2026-12-06

### Neu
- **Bebilderte Anleitung:** [ANLEITUNG.md](ANLEITUNG.md) erklärt Tubeum Schritt für Schritt mit
  Bildschirmfotos – Installieren, Bedienung, Zoomen und Ansichten, Radioregal und Katalog,
  Sender & Medien, Datenschutz.
- Neues Radio im Katalog: **Grundig 4090** (1956) aus eigenen Fotos – acht Tasten mit gedrücktem
  Bild, drehbare Ferritantenne mit Peilanzeige (wirkt nur bei gedrückter Taste FA), fünf
  Klangregler als Rändelräder, magisches Auge EM34.
- **Tubeum Maker** ist jetzt öffentlich: https://oxi75.github.io/tubeum-maker/ – damit baust du
  eigene Radios als `.radio`-Datei.
- Weitere magische Augen: **EM71** und **EM72**; die **EM83** kann auch als Stereo-Aussteuerung
  arbeiten. Der Schirm leuchtet im Schatten schwach mit, wie bei echten Röhren.
- Radios können mehr: Ferritantenne bewegt Anzeigen (Peilanzeige), eine Taste schaltet die
  Ferritantenne zu, eigenes Tastenbild bei gedrückter Nachbartaste, magisches Auge seitlich
  gesehen, Greifflächen in Knopfform.

### Geändert
- Magische Fächer EM80, EM81 und EM85 als Kuppel wie die echte Röhre; Blickwinkel des magischen
  Auges in Grad für alle Röhren.
- Flackernde Zeiger zittern gleichmäßig um eine Zeigerbreite.
- Radios mit neuen Möglichkeiten (Formatstufe bis 17) brauchen Tubeum 0.37.0 – ältere Versionen
  lehnen sie ab. Bitte die App aktualisieren („Neue Version verfügbar“ antippen).

## [0.25.2] – 2026-12-02

### Neu
- **Sender & Medien:** Im Radioregal heißt die Senderliste jetzt „Sender & Medien“ und hat drei
  Reiter – Sender, Schallplatten, Tonbänder. Jede Liste lässt sich einzeln exportieren und
  importieren; Schallplatten und Tonbänder als ZIP mit den Musikdateien.
- **Schallplatten und Tonbänder:** Für jedes Stück wählst du Art und Zustand, und das hört man –
  Schellack (akustisch oder elektrisch aufgenommen) oder Vinyl, Tonband mit 19, 9,5 oder
  4,75 cm/s oder Kompaktkassette; sauber, gut erhalten oder abgespielt.
- Radios mit nur einer TA- oder TB-Taste: Ganz oben im Menü wählst du, ob dort Schallplatten oder
  Tonbänder spielen.
- Platte bzw. Band läuft beim Radiowechsel an derselben Stelle weiter.

### Geändert
- **Sender haben nur noch eine Frequenz** statt eines Wellenbereichs – jedes Radio empfängt, was
  auf seiner Skala liegt. Kombinierte, überlappende und ausländische Bereiche funktionieren damit
  von selbst. In der gemeinsamen Liste gibst du die Frequenz in kHz oder MHz ein; am Radio wählst
  du für die eigene Liste das Band und siehst dessen Bereich.
- Eine eigene Senderliste beginnt nur mit den Sendern, die das Radio empfangen kann.
- Eigene Musik wird nur einmal gespeichert, auch wenn sie als Platte und als Band vorkommt.
- Deine Sender und deine Musik werden beim ersten Start automatisch übernommen. Alte
  Senderlisten-Dateien lassen sich weiter importieren.

## [0.23.6] – 2026-12-01

### Neu
- Einstieg per Link oder QR-Code: `https://oxi75.github.io/tubeum/#datei` öffnet gleich den
  Radio-Katalog mit **Radio-Datei öffnen** ganz oben – praktisch, wenn man vorab eine
  .radio-Datei bekommen hat. Der Einstieg gilt nur einmal, danach startet Tubeum normal.
- iPhone/iPad in Safari: Hinweis, Tubeum erst über Teilen → „Zum Home-Bildschirm“ zu
  installieren und die Datei dann dort zu öffnen (Safari und installierte App speichern getrennt)

## [0.23.4] – 2026-11-30

### Neu
- Neues Radio im Katalog: **Philips Sirius 423** (1962) aus eigenen Fotos – UKW, LW, MW, KW,
  Tastenreihe mit SPRACHE-Taste, magisches Auge EM84, Doppelknopf für die Senderwahl (vorn AM,
  hinten UKW), getrennte Regler für Bässe und Höhen
- Weitere magische Augen: EM83, EAM86, EM800 und EMM801 (Doppelband)
- Tubeum Maker: Leuchtfarbe des magischen Auges mit drei Vorschlägen oder eigener Farbe
- Radio-Dateien können für gedrückte Tasten ein eigenes Bild mit Rechteck und Transparenz
  mitbringen (Formatstufe 7) – Radios dieser Stufe brauchen Tubeum 0.23.4

### Geändert
- Magische Augen nach den Schattenbildern von radiomuseum.org abgeglichen: EM80, EM81 und EM85
  in Fächerform, EM87-Balken überlappen nur bei Vollaussteuerung, Leuchtband türkis
- Die bisherige „EMM801“ heißt richtig EMM803

## [0.23.3] – 2026-11-30

### Neu
- Neue Radios im Katalog: **RFT „Zaunkönig“** (VEB Stern-Radio Berlin, 1956) und der
  **VE 301 Wn** (1933) mit neuen Fotos aller Ansichten

### Geändert
- Radioregal: Die Radios stehen jetzt in ihren echten Größen nebeneinander – die Maße gelten für das
  Gerät selbst, nicht für das ganze Bild, und kein Radio wird mehr verzerrt

### Behoben
- Beim Hoch- und Runterwischen kippt das Radio richtig herum: nach unten wischen (Oberseite
  ansehen) kippt es nach vorn zum Betrachter
- Zaunkönig erschien im Regal zehnmal zu groß

## [0.22.0] – 2026-11-28

### Neu
- **Einmalige anonyme Zählung:** Beim ersten Start fragt Tubeum, ob es einmal an GoatCounter melden
  darf, dass es genutzt wird (Sprache, Betriebssystem, ungefähres Land – keine Cookies, kein
  Wiedererkennen). Ohne Zustimmung lässt sich die App nicht nutzen. Bestehende Installationen
  werden einmal beim nächsten Start gefragt

### Geändert
- Radio-Katalog im Hochformat: Name und Knöpfe überlappen nicht mehr; das laufende Radio ist besser
  lesbar hervorgehoben

## [0.21.3] – 2026-11-27

### Neu
- **Gemeinsame Senderliste** für alle Radios, bearbeitbar im Radioregal (Menü ☰); je Radio auf eine
  **eigene Liste** umschaltbar; Senderlisten **exportieren und importieren**
- **Startbelegung nur öffentlich-rechtlich**, soweit möglich auf historischen Frequenzen – auch
  Auslandssender auf Lang-, Mittel- und Kurzwelle
- **Radio-Katalog mit Quelle:** Tubeum-Katalog (jetzt im eigenen Repo tubeum-radios), eigene
  Adressen, Ordner bzw. Radio-Dateien auf dem Gerät
- **Radio aus dem Regal nehmen** im Info-Fenster bzw. per Rechtsklick/langem Antippen; das Regal
  zeigt, welches Radio läuft, mit „zurück zum Radio“
- Neues Radio im Katalog: **„unbekannt aus Shanghai“** (Roly, 1933) mit Skalenscheibe und
  Facettenknöpfen
- **TA/TB:** Umschalten zwischen Radioklang und bestem Klang der Datei
- Lautstärkeabhängige Röhrenverzerrung, Freischwinger-Lautsprecher, Facettenknöpfe; Wischen über
  Schrägansichten stufenweise nach oben und unten

### Geändert
- Radios stehen immer aufrecht und werden eingepasst; „Ansicht drehen“ dreht nur das Radio, Menü
  und Knöpfe bleiben oben
- Senderliste im Hochformat: Name unter der Frequenz, Symbole für Klang und Feldstärke
- Neues Info-Fenster: was Tubeum ist, woher die Radios kommen, kurzer Datenschutz
- `.radio`-Dateien enthalten keine Senderlisten mehr; sie ändern sich nur noch, wenn sich am Radio
  etwas ändert. Hinweis, wenn ein Radio eine neuere App-Version braucht
- Die bisherigen Senderlisten werden nicht übernommen – es gilt einmal die neue Startbelegung

## [0.13.0] – 2026-11-24

### Neu
- **Radioregal und Radio-Katalog:** Radios laden, aktualisieren und entfernen, `.radio`-Dateien
  öffnen; Suche im Katalog
- **Vorführradio „Groß-Super-Stereo 56“** (Fantasiegerät): Stereo mit Anzeigeröhre EMM801
  (Stereo-Quadrat), Ferro-Kopter, Mono-Taste, Sendersuchlauf, Klangregler Tiefen/Höhen,
  Plattenspieler-Taste – wird beim ersten Start automatisch geladen und lässt sich entfernen
- **Plattenspieler/Tonband:** eigene Musik über die Tasten TA/TB, wahlweise mit Platten- oder
  Bandcharakter; die Dateien bleiben auf dem Gerät
- **Englische Oberfläche** (umschaltbar)
- Tastenreihen, Klangregler und Klangregister, magische Augen verschiedener Röhrentypen,
  drehbare Ferritantenne, Kurzwelle und UKW
- **Webradio-Klang:** Sender wie im Webradio (Stereo, volle Bandbreite), Röhrenklang und
  Originalton gleich laut
- Radio-Dateien tragen eine Formatstufe: neue Versionen lesen ältere Dateien, ältere Versionen
  melden verständlich, wenn eine Datei eine neuere App braucht

### Geändert
- Radios kommen jetzt aus dem Radio-Katalog. Der **VE 301 Wn** ist vorübergehend nicht dabei –
  er kommt mit überarbeiteten Bildern zurück. Gespeicherte Sender bleiben erhalten.

## [0.5.3] – 2026-11-15

### Geändert
- VE 301 Wn: alle Ansichten aus Andreas' eigenen Freistellungen (vollständig, saubere Kanten)
- Farben über alle Ansichten angeglichen: einheitliches dunkles Bakelitbraun, Farbstiche vom
  Tageslicht und von der Wand (blau, türkis, violett) entfernt; Helligkeit wie in den Fotos
- Netzkabel endet am Gehäuse statt ins Leere zu hängen
- Rückwand abgenommen: Spiegelungen des Lautsprechers in den Innenwänden entfernt
- Starke Glanzpunkte auf dem Gehäuse gedämpft

## [0.5.2] – 2026-11-14

### Geändert
- VE 301 Wn: verstellter Entbrummer brummt kräftiger (ca. 5 dB); im Optimum unverändert leise

## [0.5.1] – 2026-11-14

### Behoben
- VE 301 Wn: Schrägansichten vollständig freigestellt – bei „schräg von rechts“ und „schräg von
  hinten rechts“ fehlte die Seitenwand, bei mehreren Schrägansichten die untere Ecke
- Rückseite: nur noch die oberen Schrauben nehmen die Rückwand ab, damit ein Tipp auf die
  Schalter nicht versehentlich die Rückwand öffnet

## [0.5.0] – 2026-11-14

### Geändert
- VE 301 Wn komplett aus der neuen Fotoserie:
  - alle Ansichten retuschiert: gleichmäßige Ausleuchtung, störende Spiegelungen gedämpft
    (natürlicher Glanz bleibt), nachgeschärft
  - einheitliche „Kameraposition“: senkrechte Kanten aufgerichtet, alle Rundgang-Ansichten gleich
    groß und auf derselben Fußlinie
  - Rundgang lückenlos alle 45° (rechte Seite aus der gespiegelten linken), dazu drei Ansichten von oben
  - Rückseite mit den echten Befestigungsschrauben als Tippflächen zum Abnehmen der Rückwand
- **Fließendes Drehen**: Wechsel im Rundgang (z. B. von vorn nach hinten zu den Schaltern) drehen
  das Gerät sichtbar über alle Zwischenwinkel; Wischen blendet sanft zum Nachbarwinkel über
- Bei abgenommener Rückwand sind Netzschalter, Wellenschalter und Entbrummer direkt am Chassis bedienbar

### Entfernt
- Unteransicht (in der neuen Fotoserie nicht enthalten)

## [0.4.0] – 2026-11-14

### Hinzugefügt
- **Feldstärke je Sender** (schwach / mittel / stark), einstellbar in der Senderliste:
  starke Sender sind lauter und über einen breiteren Skalenbereich zu hören (ein starker Nachbar
  überdeckt einen schwachen), schwache bleiben verrauscht; bei starken Sendern pfeift die
  Rückkopplung früher. Die Startbelegung hat gemischte Feldstärken.
- **Rückwand abnehmen**: auf eine Befestigungsschraube der Rückseite tippen; in der geöffneten
  Ansicht setzt ein Tipp auf eine Schraube die Rückwand wieder ein. Beim ersten Besuch leuchten
  die Schrauben kurz auf.
- Skin-Format: Tippflächen zu anderen Ansichten (`viewLink`), Schwundregelung (`sound.agc`)

### Geändert
- VE 301 Wn: Frontknöpfe in braunem Bakelit ohne Zeigerstrich, wie im Original
- **Entbrummer wirkt hörbar**: verstellt brummt das Gerät kräftig (50 Hz), im Optimum bleibt ein
  leises Restbrummen. Er startet leicht verstellt – man sucht das Minimum.
- Kleine Regler (Entbrummer) lassen sich in jede Richtung wischen; größere Greiffläche am Handy

### Behoben
- Knopfstellungen wurden nach einer Bewegung mit dem Stand vom Anfang der Bewegung gespeichert;
  jetzt zählt die Endstellung (auch beim Verlassen der Seite)

## [0.3.0] – 2026-11-13

### Geändert
- VE 301 Wn komplett aus eigenen Fotos des Geräts (Schaub, Pforzheim):
  - Vorderseite perspektivisch entzerrt, mit dem echten Skalenfenster und der festen Marke
  - Skalenscheibe wie im Original (0–100), Sendernamen an den historischen Frequenzen
    (Stuttgart 574 kHz, Berlin 841 kHz, Deutschlandsender 191 kHz …); Eichung mit
    wellenlängen-linearem Drehkondensator
  - Knöpfe als perspektivisch gezeichnete Riffelknöpfe: beim Drehen laufen Riffeln und
    Zeigerstrich mit, das Licht bleibt stehen
- Netz- und Wellenschalter sitzen wieder dort, wo sie hingehören: als Kippschalter auf der
  Rückseite (Netz unten links, „Lang/Mittel“ unten rechts); der Entbrummer ist ein drehbarer Trimmer

### Hinzugefügt
- Echte Rückseite und Detailansicht „Rückwand abgenommen“ (Lautsprecher, Röhren, Chassis)
- Ansichten schräg von links und rechts, linke Seite, von oben links/rechts und von unten
- Skin-Format: perspektivischer Riffelknopf (`knob`) als Alternative zum Knopfbild

## [0.2.0] – 2026-11-13

### Hinzugefügt
- Statusleiste oben rechts:
  - Röhren-Anzeige: schwarz = aus, eingeschaltet grau und mit steigender Temperatur rot
  - Klang-Anzeige für den empfangenen Sender: **Röhrenklang** oder **Originalton** (Sender erlaubt keine
    Klangbearbeitung im Browser)
- Sendersuche prüft die Treffer im Hintergrund (Röhrenklang / Originalton / geht nicht);
  Filter „Nur Sender mit Röhrenklang zeigen“
- Zoom: zwei Finger, Doppeltippen, Strg + Mausrad; gezoomt mit einem Finger verschieben;
  Lupen-Knopf führt zurück zur Gesamtansicht
- Knöpfe haben am Handy eine Mindest-Greiffläche
- Mehrere Ansichten pro Radio (vorn, hinten, Seiten, oben/unten, Detailansichten wie „Rückwand geöffnet“):
  wischen oder Punkte unten, Übergang mit leichter Drehbewegung. Bedienelemente auf jeder Ansicht
  steuern dasselbe Gerät. VE 301 Wn: vorläufige Rückseite (Platzhalter) mit Wellen- und Netzschalter
- Ein-/Ausschalten: getrennte Zeiten für Ton, Skalenlampe und Röhren je Gerät; Ein- und Ausschaltknacks
- Netzbrumm je Gerät mit einstellbaren Oberwellen; Entbrummer als Drehregler möglich
- Update-Hinweis: Die App prüft beim Start, beim Zurückholen in den Vordergrund und stündlich auf eine
  neue Version und zeigt dann „Neue Version verfügbar – Aktualisieren“ (kein Neuladen mitten in der Sendung)
- Versionsnummer und Build-Zeit unten im Sendermenü

### Geändert
- Hintergrund um das Radio mittelgrau statt schwarz – dunkle Gehäuse sind besser zu sehen
- VE 301 Wn: Ton klingt nach dem Ausschalten in knapp einer Sekunde aus (vorher ca. 8 s); Brumm etwas deutlicher
- Begriffe „voll“/„eingeschränkt“ heißen jetzt „Röhrenklang“/„Originalton“

### Behoben
- Netzbrumm wurde doppelt mit der Röhrentemperatur gewichtet

## [0.1.0] – 2026-11-12

Erste Version: Machbarkeitsnachweis mit dem Volksempfänger VE 301 Wn.

### Hinzugefügt
- Web-App (PWA) – installierbar, Oberfläche und Radios offline verfügbar
- Radio VE 301 Wn:
  - drehende Skalenscheibe (Mittel- und Langwelle), angetrieben vom Abstimmknopf
  - drehbare Knöpfe für Lautstärke, Abstimmung und Rückkopplung, Licht bleibt beim Drehen stehen
  - Kippschalter für Wellenbereich und Netz (im Original auf der Rückseite)
- Klang:
  - Röhren heizen nach dem Einschalten ca. 20 Sekunden auf
  - Rauschen, Knistern und Überlagerungspfeifen zwischen den Sendern
  - Rückkopplung: lauter und trennschärfer, zu weit aufgedreht pfeift der Empfänger
  - Bandfilter, Röhrensättigung und Lautsprecherfärbung je Gerät und Wellenbereich
- Senderliste: Sender suchen (radio-browser.info) und auf Band und Frequenz legen
- Startbelegung: Deutschlandfunk, Deutschlandfunk Kultur und NDR Info auf Langwelle;
  SWR1, SWR3, WDR 4, Bayern 1, SWR4 und Ballermann Radio auf Mittelwelle
- Zwei Abspielmodi: „voll“ (Sender erlaubt Klangbearbeitung) und „eingeschränkt“
- Sperrbildschirm-Steuerung (Media Session)

[Unveröffentlicht]: https://github.com/Oxi75/tubeum
[0.2.0]: https://github.com/Oxi75/tubeum
[0.1.0]: https://github.com/Oxi75/tubeum
