# Tubeum

**Vintage tube radio simulator** – Webradio mit dem Aussehen, der Bedienung und dem Klang historischer Röhrenradios.

**▶ App öffnen: https://oxi75.github.io/tubeum/**

Röhren, die erst aufheizen müssen, eine Skala, die beim Einschalten zu leuchten beginnt, Rauschen
und Pfeifen zwischen den Sendern, ein magisches Auge, das mit der Musik zuckt – und der Klang
eines alten Röhrenradios. Dahinter laufen echte Internet-Radiosender.

Tubeum selbst bringt kein Radiomodell mit – die Radios kommen aus dem **Radio-Katalog**
([tubeum-radios](https://github.com/Oxi75/tubeum-radios)) oder als `.radio`-Datei. Beim ersten
Start lädt die App das Vorführradio **„Groß-Super-Stereo 56“** – ein Fantasiegerät, kein echtes
Modell. Ebenfalls im Katalog: **„unbekannt aus Shanghai“** (Roly, 1933) mit Skalenscheibe.

## Installieren

Tubeum ist eine Web-App (PWA) und läuft im Browser – ohne App-Store.

- **Android (Chrome):** Seite öffnen → Menü ⋮ → „App installieren“ bzw. „Zum Startbildschirm hinzufügen“
- **iPhone/iPad (Safari):** Seite öffnen → Teilen-Symbol → „Zum Home-Bildschirm“
- **PC (Chrome/Edge):** Seite öffnen → Installieren-Symbol in der Adressleiste

## Bedienung (Groß-Super-Stereo 56)

| Element | Funktion |
|---|---|
| Taste AUS / LW MW KW UKW | Ausschalten bzw. Wellenbereich wählen – die Röhren brauchen etwa 25 Sekunden |
| Taste TA | Plattenspieler: spielt eigene Musik (MP3 usw., bleibt auf dem Gerät) |
| Lautstärke | linker großer Knopf |
| Sender | rechter großer Knopf |
| Tiefen, Höhen | kleine Knöpfe unten |
| Ferro-Kopter | kleiner Knopf links oben: dreht die Antenne – Sender auf LW/MW werden je nach Richtung lauter oder leiser |
| Suchlauf ◀◀ ▶▶ | fährt zum nächsten gut empfangbaren Sender (erneut drücken hält an) |
| Mono | schaltet auf Mono |
| Anzeigeröhre | zwei Leuchtbalken zeigen die Abstimmung; das kleine Quadrat leuchtet bei Stereo-Empfang (nur UKW) |
| ☰ oben rechts | Senderliste: Sender suchen und auf eine Frequenz legen; Radioregal |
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

## Senderlisten

- **Eine gemeinsame Senderliste für alle Radios:** Jedes Radio empfängt die Sender, die auf seiner
  Skala liegen. Bearbeiten im Radioregal über das Menü ☰ oben links.
- **Eigene Liste für ein Radio:** im Senderpanel des Radios umschalten (z. B. nur amerikanische
  Sender für ein amerikanisches Radio) – sie beginnt als Kopie der gemeinsamen.
- **Exportieren und Importieren** als Datei. Senderlisten stecken weder in der App noch in
  `.radio`-Dateien.
- Die Startbelegung enthält nur öffentlich-rechtliche Sender, soweit möglich auf ihren historischen
  Frequenzen.

## Gut zu wissen

- **Daten bleiben auf deinem Gerät.** Senderlisten, Einstellungen, Radios und eigene Musik werden
  nur lokal im Browser gespeichert. Es gibt kein Konto, keine Werbung und kein Tracking.
- **Einmalige Zählung:** Beim ersten Start fragt Tubeum, ob es einmal anonym an
  [GoatCounter](https://www.goatcounter.com/help/privacy) melden darf, dass es genutzt wird –
  Sprache, Betriebssystem und ungefähres Land (aus der IP-Adresse, die nicht gespeichert wird).
  Keine Cookies, kein Wiedererkennen, danach keine weiteren Meldungen. Ohne diese Zustimmung lässt
  sich die App nicht nutzen.
- Die App verbindet sich mit den **Servern der Radiosender** (zum Abspielen) und bei der
  Sendersuche mit **radio-browser.info** (freie Senderdatenbank).
- **„Originalton“** statt **„Röhrenklang“**: Manche Sender erlauben dem Browser keine
  Klangbearbeitung. Sie spielen dann ohne Röhrenklang, nur mit Rauschen und Abstimmeffekt.
  Die Sendersuche zeigt das schon vor dem Speichern an.
- Programme, Sendernamen und Marken gehören den jeweiligen Rundfunkanbietern.
  Tubeum steht in keiner Verbindung zu ihnen.

## Rechtliches

© 2026 Oxi75 – alle Rechte vorbehalten, siehe [LICENSE](LICENSE).
Die App darf jeder kostenlos nutzen – den Link gern weitergeben!
Verwendete Open-Source-Bestandteile: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
Änderungen: [CHANGELOG.md](CHANGELOG.md).

Dieses Repository enthält nur die gebaute Web-App.
