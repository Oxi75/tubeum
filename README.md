# Tubeum

**Vintage tube radio simulator** – Webradio mit dem Aussehen, der Bedienung und dem Klang historischer Röhrenradios.

**▶ App öffnen: https://oxi75.github.io/tubeum/**

**📖 [Anleitung mit Bildern](ANLEITUNG.md)** – Installieren, Bedienung, Radioregal, Sender & Medien

Röhren, die erst aufheizen müssen, eine Skala, die beim Einschalten zu leuchten beginnt, Rauschen
und Pfeifen zwischen den Sendern, ein magisches Auge, das mit der Musik zuckt – und der Klang
eines alten Röhrenradios. Dahinter laufen echte Internet-Radiosender.

Tubeum selbst bringt kein Radiomodell mit – die Radios kommen aus dem **Radio-Katalog**
([tubeum-radios](https://github.com/Oxi75/tubeum-radios)) oder als `.radio`-Datei. Beim ersten
Start lädt die App das Vorführradio **„Groß-Super-Stereo 56“** – ein Fantasiegerät, kein echtes
Modell. Ebenfalls im Katalog u. a.: **Grundig 4090** (1956), **Philips Sirius 423** (1962),
RFT **„Zaunkönig“** (1956), **VE 301 Wn** (1933) und **„unbekannt aus Shanghai“** (Roly, 1933).

Eigene Radios baust du mit dem **Tubeum Maker**: https://oxi75.github.io/tubeum-maker/

## Installieren

Tubeum ist eine Web-App (PWA) und läuft im Browser – ohne App-Store.

- **Android (Chrome):** Seite öffnen → Menü ⋮ → „App installieren“ bzw. „Zum Startbildschirm hinzufügen“
- **iPhone/iPad (Safari):** Seite öffnen → Teilen-Symbol → „Zum Home-Bildschirm“
- **PC (Chrome/Edge):** Seite öffnen → Installieren-Symbol in der Adressleiste

## Bedienung (Groß-Super-Stereo 56)

| Element | Funktion |
|---|---|
| Taste AUS / LW MW KW UKW | Ausschalten bzw. Wellenbereich wählen – die Röhren brauchen etwa 25 Sekunden |
| Taste TA | Plattenspieler: spielt deine Schallplatten (eigene Musik, siehe „Sender & Medien“) |
| Lautstärke | linker großer Knopf |
| Sender | rechter großer Knopf |
| Tiefen, Höhen | kleine Knöpfe unten |
| Ferro-Kopter | kleiner Knopf links oben: dreht die Antenne – Sender auf LW/MW werden je nach Richtung lauter oder leiser |
| Suchlauf ◀◀ ▶▶ | fährt zum nächsten gut empfangbaren Sender (erneut drücken hält an) |
| Mono | schaltet auf Mono |
| Anzeigeröhre | zwei Leuchtbalken zeigen die Abstimmung; das kleine Quadrat leuchtet bei Stereo-Empfang (nur UKW) |
| ☰ oben rechts | Menü: Sender suchen und auf eine Frequenz legen, Schallplatten abspielen; Radioregal |
| Kreis oben rechts | Röhren: schwarz = aus, grau → rot = heizen auf |
| Röhren-Symbol oben rechts | gefüllt = Röhrenklang, durchgestrichen = Originalton (siehe unten) |

Knöpfe mit dem Finger im Kreis drehen, am PC auch mit dem Mausrad.

- **Zoomen:** mit zwei Fingern, Doppeltippen neben die Knöpfe oder Strg + Mausrad. Gezoomt mit einem
  Finger verschieben; die Lupe oben führt zurück zur Gesamtansicht.
- **Radio drehen:** wischen (am PC Pfeiltasten) oder die Punkte unten antippen – Rückseite, Seiten,
  und mit einem Tipp auf die Rückwand ein Blick ins Innere.
- **Feldstärke:** In der Senderliste kann jeder Sender schwach, mittel oder stark sein – starke
  Sender sind lauter und breiter, schwache rauschen mehr.
- **Neue Version:** Die App meldet sich mit „Neue Version verfügbar“ – antippen zum Aktualisieren.
  Die Versionsnummer steht unten in der Senderliste.
- **Sprache:** Deutsch oder Englisch, unten in der Senderliste umschaltbar.

## Radioregal und Radio-Katalog

- **Radioregal** (☰ → Radioregal): alle Radios auf diesem Gerät – antippen schaltet um. Oben steht,
  welches Radio gerade läuft, mit „zurück zum Radio“.
- **Radio aus dem Regal nehmen:** im Info-Fenster (i am Schild) per Papierkorb oder mit Rechtsklick
  bzw. langem Antippen. Das laufende Radio lässt sich nicht herausnehmen. Deine Sender bleiben.
- **Radio-Katalog durchsuchen** (letztes Feld im Regal): Radios laden und aktualisieren. Oben wählst
  du die Quelle – den Tubeum-Katalog, eine eigene Adresse oder einen Ordner bzw. Radio-Dateien auf
  deinem Gerät. Eine einzelne `.radio`-Datei, die du z. B. per Mail bekommen hast, öffnest du dort
  ebenfalls.

## Sender & Medien

Im Radioregal (Menü ☰ oben links) unter **Sender & Medien** – drei Reiter, alles gilt für alle Radios:

- **Sender:** eine gemeinsame Senderliste. Ein Sender hat nur eine Frequenz (Eingabe in kHz oder
  MHz) – jedes Radio empfängt ihn, wenn die Frequenz auf seiner Skala liegt, auch bei ungewöhnlichen
  oder ausländischen Wellenbereichen. Was ein Radio nicht empfangen kann, zeigt es nicht an.
- **Eigene Senderliste für ein Radio:** im Menü des Radios umschalten (z. B. nur amerikanische
  Sender für ein amerikanisches Radio). Sie beginnt als Kopie der Sender, die dieses Radio empfangen
  kann; neue Sender legst du dort auf ein Band und eine Frequenz.
- **Schallplatten** (Taste TA) und **Tonbänder** (Taste TB): eigene Musikdateien (MP3 usw.). Für
  jedes Stück wählst du **Art** und **Zustand** – das hört man:
  - Schallplatte: Schellack mit akustischer Aufnahme (vor 1925, sehr schmal), Schellack 78 U/min
    (rauscht, wenig Höhen) oder Vinyl (leise, voller Klang)
  - Tonband: 19, 9,5 oder 4,75 cm/s (je langsamer, desto dumpfer und verrauschter) oder
    Kompaktkassette
  - Zustand: sauber, gut erhalten, abgespielt bzw. altes Band
- Radios mit **nur einer** TA- oder TB-Taste: Ganz oben im Menü wählst du, ob dort Schallplatten
  oder Tonbänder spielen.
- **Platte bzw. Band läuft weiter:** Wechselst du das Radio, spielt das neue an derselben Stelle
  weiter.
- **Exportieren und Importieren:** jede Liste einzeln – Sender als kleine Datei, Schallplatten und
  Tonbänder als ZIP mit den Musikdateien (gut als Sicherung und zum Umziehen auf ein anderes
  Gerät). Senderlisten und Musik stecken weder in der App noch in `.radio`-Dateien.
- Die Startbelegung enthält nur öffentlich-rechtliche Sender, soweit möglich auf ihren historischen
  Frequenzen.

## Gut zu wissen

- **Daten bleiben auf deinem Gerät.** Senderlisten, Einstellungen, Radios und eigene Musik werden
  nur lokal im Browser gespeichert. Es gibt kein Konto, keine Werbung und kein Tracking.
- **Eigene Musik wird kopiert,** nicht verlinkt: Tubeum legt eine Kopie im Speicher des Browsers
  ab (jede Datei nur einmal, auch wenn sie als Platte und als Band vorkommt). Die Originaldatei
  kannst du danach verschieben oder löschen. Die Kopie gibt es nur auf diesem Gerät und in diesem
  Browser – wer die Browserdaten löscht oder die App deinstalliert, verliert sie. Zur Sicherung:
  Liste exportieren.
- **Einmalige Zählung:** Beim ersten Start fragt Tubeum, ob es einmal anonym an
  [GoatCounter](https://www.goatcounter.com/help/privacy) melden darf, dass es genutzt wird –
  Sprache, Betriebssystem und ungefähres Land (aus der IP-Adresse, die nicht gespeichert wird).
  Keine Cookies, kein Wiedererkennen, danach keine weiteren Meldungen. Ohne diese Zustimmung lässt
  sich die App nicht nutzen.
- Die App verbindet sich mit den **Servern der Radiosender** (zum Abspielen) und bei der
  Sendersuche mit **radio-browser.info** (freie Senderdatenbank). Für Podcasts sucht sie in der
  **ARD Audiothek** und im Podcast-Verzeichnis (**Apple-Suche**) und lädt Folgen direkt vom
  jeweiligen Anbieter.
- **„Originalton“** statt **„Röhrenklang“**: Manche Sender erlauben dem Browser keine
  Klangbearbeitung. Sie spielen dann ohne Röhrenklang, nur mit Rauschen und Abstimmeffekt.
  Die Sendersuche zeigt das schon vor dem Speichern an.
- Programme, Sendernamen und Marken gehören den jeweiligen Rundfunkanbietern.
  Tubeum steht in keiner Verbindung zu ihnen.

## Rechtliches

© 2026 Oxi75 – alle Rechte vorbehalten, siehe [LICENSE](LICENSE).
Die App darf jeder kostenlos nutzen – den Link gern weitergeben!
Verwendete Open-Source-Bestandteile: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
Änderungen: [CHANGELOG.md](CHANGELOG.md). Anleitung: [ANLEITUNG.md](ANLEITUNG.md).

Dieses Repository enthält nur die gebaute Web-App.
