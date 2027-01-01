# Änderungen

Hier stehen alle wichtigen Änderungen an der LISA-App. Der Aufbau folgt [Keep a Changelog](https://keepachangelog.com/de/), die Nummern folgen [Semantic Versioning](https://semver.org/lang/de/):

- **Erste Stelle:** großer Umbruch, etwa geänderte Spielregeln oder gespeicherte Dateien, die sich nicht mehr öffnen lassen
- **Zweite Stelle:** neue Funktionen
- **Dritte Stelle:** Korrekturen und Feinschliff

## [1.3.0] – 2027-01-01

### Neu

- Auf dem Handy wechselt beim »Erforschen« ein Umschalter zwischen »Muster«, »Spalten vergleichen« und »Zahlen«.
- Die Einstellungen sind in die Gruppen »Spiel«, »Ansicht« sowie »Speichern und zurücksetzen« geordnet. Die App merkt sich, welche davon aufgeklappt sind.

### Geändert

- Das Tempo steht direkt unter den Spielknöpfen, auf dem Handy ganz oben in den Einstellungen.
- Der Einleitungstext erscheint nur noch beim ersten Besuch.
- Auf dem Handy stehen die Spielarten in einer Reihe, und das Spielfeld ist höher. Hell und Dunkel stehen dort unter »Ansicht«.
- Ist das gemerkte Blatt schon fertig, öffnet die App es von oben.
- Die HTML-Datei ist innen neu geordnet. An den Mustern ändert sich dadurch nichts.

### Behoben

- »Die Grenze« lässt sich auf dem Papier wieder bis Spalte 60 ziehen, auch wenn der Bildschirm dafür zuerst zu schmal ist. Die Kästchen werden dabei kleiner.

## [1.2.1] – 2027-01-01

### Geändert

- Die Lizenzangaben in der Anleitung brauchen weniger Zeilen.

### Behoben

- Beim »Weg zurück« steht »Das Spiel« auch auf breiten Bildschirmen links unter dem Hinweis.
- »Die Grenze« zeigt beim ersten Öffnen, wie die Unruhe Zeile für Zeile hereinwandert, statt sofort das fertige Bild. Der blasse Kern daneben reicht auch auf breiten Bildschirmen bis zum Rand.

## [1.2.0] – 2027-01-01

### Neu

- Spielart »Eintauchen« auf dem Blatt: In drei Stationen geht es zum Kern des Spiels.
  - **Der Kern:** Das Muster wächst schräg und ohne rechten Rand.
  - **Die Grenze:** Ein verschiebbarer rechter Rand zeigt, wie die Unruhe ins Muster wandert.
  - **Der Weg zurück:** Zu jeder Zeile erscheinen ihre möglichen Vorgänger.
- Neben den Zeilen kann statt der Zweierzahl eine Dreierzahl stehen, die auch offene und ausgefüllte Kreise unterscheidet. Die Kurve beim Erforschen richtet sich danach.

### Geändert

- Die Spielarten für das Blatt stehen in zwei Reihen.

## [1.1.1] – 2027-01-01

### Neu

- Bei den Lizenzangaben, am Ende der Einstellungen und der Anleitung, führt ein Link zum Impressum.

### Geändert

- Die Lizenzangaben sind auf mehrere Zeilen verteilt und dadurch leichter zu lesen.

## [1.1.0] – 2026-12-31

### Neu

- Beim Erforschen auf dem Blatt lassen sich bis zu elf schmalere Spielfelder in 3D dazulegen und vergleichen.
- Ein Link führt aus der App zum Blogbeitrag.
- Versionsnummer und Datum stehen bei den Lizenzangaben, am Ende der Einstellungen und der Anleitung.

### Geändert

- Die Zahlen neben den Zeilen und Schichten werden jetzt von links nach rechts berechnet: Das linke Kästchen zählt 1, jedes weitere doppelt so viel. So zählt jede Spalte bei jeder Breite gleich viel.

### Behoben

- »Erforschen« ragt nicht mehr aus dem Umschalter für die Spielart heraus.

## [1.0.0] – 2026-12-30

Erste veröffentlichte Fassung, erschienen zum [Blogbeitrag](https://apfelfreunde.de/2026/12/30/life-in-silent-areas/).

- Spielfeld als Blatt oder als Turm in 3D
- Drei Spielarten: »Zuschauen«, »Selbst malen« (nur auf dem Blatt) und »Erforschen«
- Turm als Stapel aus Karopapier oder aus Kugeln und Stäben
- Blätter und Türme als Datei speichern und wieder öffnen oder als Bild sichern
- Anleitung in der App, helle und dunkle Oberfläche

[1.3.0]: https://github.com/andreas-apfelfreunde-de/Life-in-silent-areas/compare/v1.2.1...v1.3.0
[1.2.1]: https://github.com/andreas-apfelfreunde-de/Life-in-silent-areas/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/andreas-apfelfreunde-de/Life-in-silent-areas/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/andreas-apfelfreunde-de/Life-in-silent-areas/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/andreas-apfelfreunde-de/Life-in-silent-areas/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/andreas-apfelfreunde-de/Life-in-silent-areas/tree/v1.0.0
