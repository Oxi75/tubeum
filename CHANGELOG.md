# Changelog

Alle nennenswerten Änderungen an Tubeum. Format nach
[Keep a Changelog](https://keepachangelog.com/de/1.1.0/), Versionen nach
[Semantic Versioning](https://semver.org/lang/de/).

## [Unveröffentlicht]

### Geplant
- Radios als `.radio`-Datei importieren, Radio-Auswahl („Regal“)
- Saba Freiburg Vollautomatic: Tastenreihe, UKW, magisches Auge, Abstimm-Automatik
- Skin-Editor (privat, wird nicht veröffentlicht)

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
